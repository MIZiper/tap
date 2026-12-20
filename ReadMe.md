# TAP Analysis Platform

TAP 是一个“多应用协同开发”仓库：每个应用都可以独立运行、独立构建，同时通过明确的库、服务 API 和前端包边界复用相似能力。

当前仓库通过 Git submodule 聚合以下项目：

| 子模块 | Python 包 / 前端包 | 技术栈 | 作用 | 当前复用关系 |
|---|---|---|---|---|
| `dac_core` | `miz-dac` | Python | DAC（Data Action Context）分析框架核心，支持桌面端与 Web 端 | 被 `dac_web` 使用 |
| `dac_web` | `miz-dac_web` / `@mizip/dac_web` | FastAPI + Svelte 5 | DAC 网页版：分析会话、项目存储、可视化、Keycloak | 依赖 `dac_core` |
| `rdb` | `miz-metahub` / `@mizip/metahub` | FastAPI + Svelte 5 | MetaHub：标签目录、层级标签、exposed 可见性、下游绑定与深度检索 | 可选标签目录服务，被 TC 调用 |
| `rdb` | `miz-tc` / `@mizip/tc` | FastAPI + Svelte 5 | TC（TemplateClient）核心包：基础 item、标签目录、认证/权限/审阅/可见性、可复用 `create_app()` 与 UI 组件 | 被 RDB 应用和独立 TC 使用 |
| `rdb` | `miz-rdb` / `@mizip/rdb` | FastAPI + Svelte 5 | RDB 应用：类型化内容、JSONB、跨类型检索/聚合、文件、source link/push 贡献 | 依赖 TC 核心包 |
| `tpl` | `tpl-backend` / `tpl-frontend` | FastAPI + Svelte 5 / Tauri 2 | 测试计划与执行记录（Web + 便携桌面版） | 当前独立 |
| `tpl` | `rsp-backend` / `rsp-frontend` | FastAPI + Svelte 5 | 风险 / 方案 / 项目 FMEA 管理 | 当前暂缓开发 |

> `rsp` 目前没有开发计划，文档中仅保留端口与目录信息，不作为当前工作重点。

## 现状与目标

当前真实依赖：

```text
dac_web  ──> dac_core

rdb app  ──> tc（miz-tc / @mizip/tc）

tc       ──(可选，TC_TAG_PROVIDER=metahub)──> metahub
```

当前尚未发生、但需要逐步靠近的目标：

```text
dac_web ──┐
          ├──> tc（资源存储、搜索、聚合、文件、权限、审阅）
tpl     ──┘

所有应用 ──> Keycloak（统一用户、角色、权限）
所有需要审阅的应用 ──> 统一或可适配的状态流
```

重点目标：

- `dac_web` 和 `tpl` 逐步成为 TC 的实例，复用资源搜索与存储结构。
- 用户系统统一使用 Keycloak，后端验证 JWT，前端只做展示与交互。
- 审阅流程、角色命名、发布状态尽量复用 TC 的机制，避免各应用重复造一套。
- 子模块仍能独立开发、独立测试、独立部署。

## Workspace 结构

根目录同时维护 Python 与前端两个 workspace。

### Python（uv）

根 `pyproject.toml` 的成员：

```text
dac_core
dac_web/backend
rdb/mh-backend
rdb/tc-backend
rdb/rdb-backend
```

不在根 uv workspace 内：

```text
tpl/tpl-backend
tpl/rsp-backend
```

这两个项目各自维护 `uv.lock`，需要在各自目录下执行 `uv run`。

### 前端（pnpm）

根 `pnpm-workspace.yaml` 的成员：

```text
dac_web/dac-frontend   @mizip/dac_web
rdb/mh-frontend        @mizip/metahub
rdb/tc-frontend        @mizip/tc
rdb/rdb-frontend       @mizip/rdb
tpl/tpl-frontend       tpl-frontend
```

不在根 pnpm workspace 内：

```text
tpl/rsp-frontend
```

根 `overrides` 已为 `@mizip/dac_web`、`@mizip/metahub`、`@mizip/tc` 预置了 `workspace:*`；当前 `@mizip/rdb` 实际依赖 `@mizip/tc`。

## 固定开发端口

固定端口来自各子模块的 `.vscode/tasks.json`，用于本地开发与联调。不要随意改动；如确需修改，必须同步更新对应子模块的 VS Code 任务和根文档。

| 应用 | PostgreSQL | 后端 | 前端 | Keycloak client / realm | VS Code 组合任务 |
|---|---:|---:|---:|---|---|
| `dac_web` | 5431 | 8031 | 5131 | `miz` / `master` | DAC |
| `rdb` TC | 5430 | 8030 | 5130 | `miz` / `master` | TC / TClient |
| `rdb` MetaHub | 5433 | 8033 | 5133 | `miz` / `master` | MetaHub |
| `tpl` | 5437 | 8037 | 5137 | `miz` / `master` | TPL |
| `tpl` RSP（暂缓） | 5439 | 8039 | 5139 | 无 | RSP（仅子模块） |
| Keycloak | - | 8080 | - | realm `master` | 外部服务 |

说明：

- 前端通过 `VITE_API_PORT` 指向对应后端；Vite 默认只代理 `/api`（`dac_web` 还代理 `/app`、`/mpl`）。
- `dac_core` 是库，没有固定端口。
- Keycloak 统一使用 realm `master`、client `miz`，环境变量统一使用 `KEYCLOAK_*`。
- `tpl` 已接入 Keycloak 登录/JWT（用于创建文档和关联 TC）；未配置 Keycloak 时仍可作为本地工具使用。
- MetaHub 与 TC 是两个独立后端，可以分别启动，也可以使用根任务的 `RDB: Full`（或 `rdb/` 下的 `Full MHC`）。MetaHub 使用统一 Keycloak 约定与 `MH_AUTH_DISABLED=true` 本地开发认证；`metahub:edit` 管理标签/分类/绑定，`tap:admin` 管理客户端与删除操作。
- 根目录 `.vscode/tasks.json` 也提供了 `DAC`、`TC`、`MetaHub`、`RDB: Full`、`TPL` 组合任务。

## 快速开始

首次拉取：

```bash
git submodule update --init --recursive
```

安装根 workspace 依赖：

```bash
uv sync
pnpm install
```

注意：

- 根 `uv sync` 只安装根 uv workspace 成员；`tpl/tpl-backend`、`tpl/rsp-backend` 需要进入各自目录运行 `uv run` 时再安装。
- `tpl/rsp-frontend` 不在根 pnpm workspace，需在 `tpl/rsp-frontend` 内单独安装。
- 本地数据库或联调前，如环境中有代理，先取消：
  ```bash
  unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY
  ```

## 运行各应用

推荐直接使用各子模块根目录或根目录 `.vscode/tasks.json` 的 VS Code 任务；它们已经配置好固定端口、数据库端口和环境变量。

### dac_core

```bash
# 运行核心测试
uv run pytest dac_core/tests

# 桌面 GUI（需要安装 GUI 可选依赖，见 dac_core/README.md）
uv run dac-bin
```

### dac_web

在 `dac_web/` 下使用 VS Code 任务：

- `(dev) Start DAC PostgreSQL`
- `(dev) Start DAC backend`
- `(dev) Start DAC frontend`
- 或组合任务 `DAC`

手动等价命令（需在 `dac_web/` 下执行，并使用任务中的后端环境变量）：

```bash
cd backend
POSTGRES_PORT=5431 DBSTORE=true \
LOG_DIR=../storage/logs/ PROJECT_DIR=../storage/projects/ \
KEYCLOAK_URL=http://localhost:8080 KEYCLOAK_URL_PUBLIC=http://localhost:8080 \
KEYCLOAK_REALM=master KEYCLOAK_CLIENT_ID=miz \
uv run uvicorn --reload --port=8031 dac_web.main:app

cd ../dac-frontend
VITE_API_PORT=8031 pnpm run dev --port 5131
```

### rdb / MetaHub 与 TC

在 `rdb/` 下使用 VS Code 任务：

- MetaHub：`MetaHub: PostgreSQL`、`MetaHub: backend`、`MetaHub: frontend`，或组合任务 `MetaHub`
- RDB：`RDB: PostgreSQL`、`RDB: backend`、`RDB: frontend`，或组合任务 `RDB`
- 两者一起：`RDB: Full`
- 独立 TC：根目录任务 `TC`（使用 RDB 相同端口，二选一启动，`TC_AUTH_DISABLED=true`）

RDB 是独立下游应用，依赖可发布的 TC 核心包（`miz-tc` / `@mizip/tc`）。TC 核心包也可以单独运行，仅提供基础 item、标签目录、权限/审阅和可见性，不包含 RDB 的类型化内容、文件、查询/聚合或 source link。

手动等价命令：

```bash
# RDB
cd rdb/rdb-backend
POSTGRES_PORT=5430 \
KEYCLOAK_URL=http://localhost:8080 KEYCLOAK_URL_PUBLIC=http://localhost:8080 \
KEYCLOAK_REALM=master KEYCLOAK_CLIENT_ID=miz \
uv run uvicorn --reload --port=8030 rdb.main:app

cd rdb/rdb-frontend
VITE_API_PORT=8030 pnpm run dev --port 5130

# 独立 TC 核心（与 RDB 共用端口，二选一启动）
cd rdb/tc-backend
POSTGRES_PORT=5430 TC_TAG_PROVIDER=local TC_AUTH_DISABLED=true \
uv run uvicorn --reload --port=8030 tc.main:app

cd rdb/tc-frontend
VITE_API_PORT=8030 pnpm run dev --port 5130

# MetaHub
cd rdb/mh-backend
POSTGRES_PORT=5433 MH_AUTH_DISABLED=true \
uv run uvicorn --reload --port=8033 metahub.main:app

cd rdb/mh-frontend
VITE_API_PORT=8033 pnpm run dev --port 5133
```

RDB/TC 通过 `TC_METAHUB` 访问 MetaHub，默认值为 `localhost:8033`。TC 镜像 MetaHub 目录时使用 `TC_TAG_PROVIDER=metahub`；可用 `TC_METAHUB_CLIENT=<client key>` 只同步某个客户端的标签，并用 `TC_METAHUB_TOKEN` / `METAHUB_SYNC_TOKEN` 做服务端同步认证。快照使用稳定 ref（`metahub:tag:<uuid>` / `metahub:category:<uuid>`），TC 按 ref 映射本地标签；下游选择器只展示 `exposed=true` 的标签。MetaHub 的 `POST /api/search/deep` 只计算标签/绑定关系，不抓取 item；TC/RDB 的 `POST /api/nodes/deep-search` 消费关系结果并显示本地可见资源。Binding 不保存 link，节点页地址由 client 的 `ui_url` 生成；description/title/tags 缓存自 client 的 `/api/nodes/{id}/display` 并支持手动刷新。TC/RDB 资源列表的标签 chip 旁直接显示到 MetaHub `/tags/:ref` 的跳转链接（`TC_METAHUB_UI` 默认 `http://localhost:5133`），标签搜索页不再重复放跳转按钮；不向 MetaHub 查询绑定信息，所有绑定内容都在 MetaHub 页面展示。

### tpl

在 `tpl/` 下使用 VS Code 任务：

- `(TPL) PostgreSQL`
- `(TPL) backend`
- `(TPL) frontend`
- 或组合任务 `TPL`

手动等价命令：

```bash
cd tpl/tpl-backend
DATABASE_URL=postgresql://postgres:password@localhost:5437/tpl \
KEYCLOAK_URL=http://localhost:8080 KEYCLOAK_URL_PUBLIC=http://localhost:8080 \
KEYCLOAK_REALM=master KEYCLOAK_CLIENT_ID=miz \
uv run uvicorn --reload --port=8037 tpl.main:app

cd tpl/tpl-frontend
VITE_API_PORT=8037 pnpm run dev --port 5137
```

> TPL 后端已接入 Keycloak JWT，用于创建文档和关联 TC；未配置 Keycloak 时仍可作为本地工具使用。

### rsp（暂缓）

端口保留为 PostgreSQL `5439`、后端 `8039`、前端 `5139`。当前不安排开发。

## 外部链接与状态

当前 `dac_web` 和 `tpl` 可以通过外部系统关联 RDB 应用中的已存在 item（TC 核心 item + RDB 扩展）：

1. 用户在 RDB 应用中创建统一的 **Source Item**（`SourceItem.v00`），只填标题、描述、标签和可见性。
2. 用户在应用中执行“关联 TC 节点”，从“未链接的 Source Item”中选择；source 应用在链接请求中带上具体 `data_type`。
3. RDB 应用在自己的 `rdb_source_links` / `rdb_contents` 表中原子写入来源链接并回填类型（`dac_web.project`、`tpl.plan`、`tpl.log`），应用保存外部节点 ID、链接和状态缓存。
4. TC 核心拥有基础 item 的标题、描述、标签和状态；RDB 提供扩展元数据/状态接口，应用只读取状态。RDB 详情页显示来源应用和跳转链接。
5. 状态属于 RDB `RDB_FROZEN_STATUSES` 集合、或节点 `frozen` 为真时，应用对应资源变只读，`/push/data` 也会拒绝写入。
6. `dac_web` 的只读项目仍允许 **Save As**，创建一份不带 TC 链接的新项目。

`dac_web` 还可以把分析结果（目前支持 `TimeData` / `FreqDomainData`）通过 `Push data to TC` action 推送为 `Tabular.v00`。多个项目可以向同一个 item 追加内容，TC 用 `node_contributions` 记录每个来源。

TPL 的 `plan` / `log` 分别关联不同 TC 节点，frozen 状态互不影响。

本地默认配置：

```text
EXTERNAL_SYSTEM=tc
EXTERNAL_SYSTEM_URL=http://localhost:8030
EXTERNAL_SYSTEM_UI_URL=http://localhost:5130
EXTERNAL_FROZEN_STATUSES=pending_review,published,archived
PUBLIC_BASE_URL=http://localhost:5131   # dac_web；tpl 为 http://localhost:5137
```

RDB 应用提供以下扩展 API（TC core 只保留基础 item API）：

```text
GET    /api/nodes/source-candidates   # unlinked Source Items
GET    /api/nodes/push-candidates     # editable, non-frozen push targets
GET    /api/nodes/{id}/state
PATCH  /api/nodes/{id}/state          # nodes:review
GET    /api/nodes/{id}/source
PUT    /api/nodes/{id}/source          # carries data_type
DELETE /api/nodes/{id}/source
PUT    /api/nodes/{id}/push/data       # frozen nodes return 423
GET    /api/nodes/{id}/contributions
GET    /api/nodes/contributions?source_system=...&source_id=...
```

接口通过 `provider` 字段抽象外部系统；当前只实现 `tc`，未来 `windchill` 使用同一链接/状态契约，一个应用实例只配置一种外部系统。

## 共享配置速查

| 项目 | 约定 |
|---|---|
| 数据库 | 每个应用独立数据库：`dac`、`tc`、`metahub`、`tpl`、`rsp` |
| TC/RDB schema | TC core 执行 `tc/db/schema.sql`；RDB 应用启动时再应用 `rdb/schema.sql`（内容/来源/文件/投影表）并 seed 数据类型 |
| dac_web schema | `backend/dac_web/db/schema.sql`，使用 PostgreSQL 18 的 `uuidv7()` |
| Keycloak | 后端校验 JWT；前端使用 `keycloak-js`，前端角色判断只用于 UI |
| Keycloak 配置 | 环境变量统一为 `KEYCLOAK_*`；本地使用 realm `master`、client `miz`、URL `http://localhost:8080` |
| 外部链接 | `EXTERNAL_SYSTEM`、`EXTERNAL_SYSTEM_URL`、`EXTERNAL_SYSTEM_UI_URL`、`EXTERNAL_FROZEN_STATUSES`、`PUBLIC_BASE_URL` |
| RDB frozen | `RDB_FROZEN_STATUSES`（兼容 `TC_FROZEN_STATUSES`，默认 `pending_review,published,archived`） |
| TC 角色 | `nodes:create`、`nodes:read_all`、`nodes:edit_any`、`nodes:review`、`nodes:visibility:{name}` |
| 应用管理角色 | `tap:admin`（`dac_web` 由 `admin_role` 配置，默认 `tap:admin`） |
| 敏感字段 | `creator_signature`、client secret、admin token 不得返回前端或写入日志 |
| 代理 | `dac_web` 前端使用 `/api`、`/app`、`/mpl`；其他前端主要使用 `/api` |

## 常用验证命令

```bash
# Python 入口可导入
uv run python -c "import dac_web.main"
uv run python -c "import tc.main, rdb.main"
uv run python -c "import metahub.main"

cd tpl/tpl-backend && uv run python -c "from tpl.main import app"
cd tpl/rsp-backend && uv run python -c "from rsp_backend.main import app"

# TC core / RDB 集成测试（需要 PostgreSQL 18，默认连接 localhost:5432/tc）
cd rdb
uv sync --all-packages --group dev
uv run --all-packages --group dev pytest -q

# 前端类型检查 / 构建（根 workspace 成员）
pnpm --filter @mizip/dac_web check
pnpm --filter @mizip/tc check
pnpm --filter @mizip/tc build:svelte
pnpm --filter @mizip/rdb check
pnpm --filter @mizip/rdb build
pnpm --filter @mizip/metahub check
pnpm --filter @mizip/metahub build:svelte
pnpm --filter @mizip/metahub build
pnpm --filter tpl-frontend check

# 不在根 workspace 的 RSP 前端
cd tpl/rsp-frontend && pnpm check

# TPL + RSP 集成测试（需先启动两个后端）
python3 tpl/scripts/test-integration.py
```

## 文档索引

- 根开发约定与复用规则：[`AGENTS.md`](./AGENTS.md)
- `dac_core`：[`dac_core/README.md`](./dac_core/README.md)
- `dac_web`：[`dac_web/README.md`](./dac_web/README.md)、[`dac_web/doc/AGENTS.md`](./dac_web/doc/AGENTS.md)、[`dac_web/doc/GOALS.md`](./dac_web/doc/GOALS.md)
- `rdb`：[`rdb/ReadMe.md`](./rdb/ReadMe.md)、[`rdb/docs/GOALS.md`](./rdb/docs/GOALS.md)、[`rdb/docs/GOALS-METAHUB.md`](./rdb/docs/GOALS-METAHUB.md)
- TC core：[`rdb/tc-backend/README.md`](./rdb/tc-backend/README.md)
- TC frontend：[`rdb/tc-frontend/README.md`](./rdb/tc-frontend/README.md)
- RDB app：[`rdb/rdb-backend/README.md`](./rdb/rdb-backend/README.md)
- MetaHub：[`rdb/mh-backend/README.md`](./rdb/mh-backend/README.md)、[`rdb/mh-frontend/README.md`](./rdb/mh-frontend/README.md)
- `tpl`：[`tpl/README.md`](./tpl/README.md)、[`tpl/AGENTS.md`](./tpl/AGENTS.md)、[`tpl/doc/GOALS.md`](./tpl/doc/GOALS.md)

`GOALS.md` 描述方向与设想，不代表已经实现；发生冲突时以代码和根 `AGENTS.md` 为准。

## 已知缺口

- `dac_web`、`tpl` 已支持关联 TC 节点，但内容和运行逻辑仍保存在各自应用，尚未成为完整 TC 实例。
- Keycloak realm/client 与环境变量名已统一，角色命名统一为 `nodes:*`、`metahub:edit` 与 `tap:admin`。
- TC 状态通过链接控制应用只读；应用自身的旧发布状态已废弃。
- 缺少统一的前端外壳、API client 和跨应用导航。
- 根 workspace 未覆盖 TPL/RSP 后端和 RSP 前端。
- `tpl` 已支持 Keycloak 登录和 `nodes:create` / `nodes:edit_any` / `tap:admin` 基础权限，尚无审阅模型。
