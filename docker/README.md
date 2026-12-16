# Docker 部署

Docker Compose 已按职责拆成三个单项目文件，另提供 GHCR 生产部署入口 `ghcr/`：

```text
docker/
├── common/
│   ├── docker-compose.yml    # MySQL、Redis、RustFS 和共享网络
│   └── .env.example          # RustFS 账号密码
├── front/
│   ├── docker-compose.yml    # academy-front 和数据库迁移
│   └── .env.example          # 端口、认证和服务连接
├── py/
│   ├── docker-compose.yml    # academy-py
│   └── .env.example          # Python 服务宿主机端口
└── ghcr/
    ├── docker-compose.yml    # 生产部署：只拉取 GitHub Actions 产出的镜像
    └── .env.example          # 镜像标签、端口、认证和服务连接
```

三个文件通过固定名称 `zhaoyao-academy-net` 连接。先启动公共服务，再按需启动前端和 Python 服务：

平台构建和部署脚本不放在 Compose 文件中，统一记录在 [`deploy/scripts/`](../deploy/scripts/)。脚本默认使用共享网络 `zhaoyao-academy-net`，具体参数和执行顺序见 [`deploy/README.md`](../deploy/README.md)。

三个本地 Compose 目录均提供 `.env.example`，复制为各自目录下的 `.env` 后按需修改。
`ghcr/` 的配置方式见后文 GitHub Actions 章节。
不要提交真实 `.env`。以下命令从仓库根目录执行，仅在首次配置时复制，避免覆盖已有配置：

```powershell
Copy-Item docker/common/.env.example docker/common/.env
Copy-Item docker/front/.env.example docker/front/.env
Copy-Item docker/py/.env.example docker/py/.env
```

common 与 front 的 RustFS 账号密码须保持一致。前端认证密钥位于
`docker/front/.env`；访问地址由请求自动推导，不依赖 URL 配置。
前端应用和迁移服务均加载同目录 `.env`，覆盖 `academy-front/.env` 中的同名配置。
Compose 的端口和连接配置通过以下 `--env-file` 显式加载。

```powershell
docker compose --env-file docker/common/.env -f docker/common/docker-compose.yml up -d
docker compose --env-file docker/front/.env -f docker/front/docker-compose.yml up -d --build
docker compose --env-file docker/py/.env -f docker/py/docker-compose.yml up -d --build
```

前端 Compose 默认不执行数据库迁移，`up` 后直接启动 Next.js。`academy-migrate` 服务被放在 `migrate` profile 下，不会随 `up` 启动；需要应用 `drizzle/` 中新增的迁移时手动运行：

```powershell
docker compose -f docker/front/docker-compose.yml run --rm academy-migrate
```

停止某个单项目：

```powershell
docker compose -f docker/front/docker-compose.yml down
docker compose -f docker/py/docker-compose.yml down
docker compose -f docker/common/docker-compose.yml down
```

查看日志：

```powershell
docker compose -f docker/front/docker-compose.yml logs -f --tail=200 academy-front academy-migrate
docker compose -f docker/py/docker-compose.yml logs -f --tail=200 academy-py
docker compose -f docker/common/docker-compose.yml logs -f --tail=200 mysql redis rustfs
```

公共服务的卷使用固定名称，拆分 Compose 项目不会丢失本地数据。若要删除数据，需显式执行：

RustFS 使用独立卷 `zhaoyao-academy-rustfs-data` 保存对象数据。

```powershell
docker compose -f docker/common/docker-compose.yml down -v
```

## GitHub Actions 打包（GHCR）

[`.github/workflows/docker-publish.yml`](../.github/workflows/docker-publish.yml) 在推送 `main`、
推送 `v*` 标签或手动触发时构建并推送三个镜像到 GitHub Packages（GHCR）：

| 镜像 | 来源 |
| --- | --- |
| `ghcr.io/bladecore1998/zhaoyaoacademy/academy-front` | `academy-front/Dockerfile` 的 `runner` 阶段 |
| `ghcr.io/bladecore1998/zhaoyaoacademy/academy-front-migrator` | 同一 Dockerfile 的 `migrator` 阶段 |
| `ghcr.io/bladecore1998/zhaoyaoacademy/academy-py` | `academy-py/Dockerfile` |

镜像地址对应本仓库 `BladeCore1998/ZhaoyaoAcademy`，不需要额外配置。镜像标签：

- 每次构建：东八区时间戳 `YYYYMMDDHHMMSS`（如 `20261216200130`）和 `sha-<7位提交号>`；
  时间戳便于对照部署时间，`sha-` 便于对照提交，两者内容一致，任选其一部署。
- 推送 `v*` 标签：额外生成 `vX.Y.Z` 与 `X.Y.Z`。
- 按项目规约不生成 `latest`。

前端的运行时配置全部来自环境变量（构建期不注入密钥），因此同一个镜像可部署到任意环境。

### 冒烟测试

三个镜像推送完成后，工作流会自动运行 `smoke-test` job：在 GitHub 托管的 Ubuntu runner 上
拉取刚推送的镜像，启动 `docker/ghcr/docker-compose.yml` 的完整栈（MySQL、Redis、RustFS），
执行 `academy-migrate`，再检查两个应用的健康接口和首页。全部通过即说明镜像可以直接部署。

- 每次推送 `main` 或 `v*` 标签都会执行，不需要本地安装 Docker。
- 想在合并前先验证：Actions → Build and Publish Images → Run workflow，选择对应分支。
- 测试使用临时卷，结束后执行 `docker compose down -v`，不会影响 GHCR 包或线上数据。

### 服务器部署（Docker 面板）

`docker/ghcr/docker-compose.yml` 是自包含的生产编排：MySQL、Redis、RustFS 和两个应用都在同一个文件里，
使用固定项目名 `zhaoyao-academy` 和固定卷名。可直接粘贴到 1Panel、宝塔或 Portainer 的 Compose 编排中，
服务器只拉取镜像，不再本地构建。公共服务版本须与 `docker/common/docker-compose.yml` 保持一致。

部署配置通过环境变量覆盖，变量清单见 `docker/ghcr/.env.example`。至少设置：

- `IMAGE_TAG`：Actions 产出的镜像标签。
- `BETTER_AUTH_SECRET`：随机的生产密钥。
- `MYSQL_PASSWORD` / `MYSQL_ROOT_PASSWORD`：生产数据库密码，修改后同步 `DATABASE_URL`。
- `RUSTFS_ACCESS_KEY` / `RUSTFS_SECRET_KEY`：对象存储密钥。

使用外部 MySQL、Redis 或 RustFS 时，删除对应服务，并把 `DATABASE_URL`、`REDIS_URL`、
`RUSTFS_ENDPOINT` 改为外部地址。

命令行方式（面板中等价于在环境变量页填写同名变量）：

```powershell
Copy-Item docker/ghcr/.env.example docker/ghcr/.env
docker compose --env-file docker/ghcr/.env -f docker/ghcr/docker-compose.yml up -d
```

首次上线时先启动公共服务并执行迁移，再启动应用：

```powershell
docker compose --env-file docker/ghcr/.env -f docker/ghcr/docker-compose.yml up -d mysql redis rustfs
# 执行数据库迁移（见下文）
docker compose --env-file docker/ghcr/.env -f docker/ghcr/docker-compose.yml up -d
```

默认端口：前端 3000、Python 8000 对宿主机开放；MySQL、Redis、RustFS 只绑定 `127.0.0.1`。
用面板的反向代理把域名指向 3000 并配置 HTTPS 即可。

### 数据库迁移

迁移由单独的 `academy-front-migrator` 镜像提供，服务放在 `migrate` profile 下，不随 `up` 启动。
表结构有变更时执行：

```powershell
docker compose --env-file docker/ghcr/.env -f docker/ghcr/docker-compose.yml run --rm academy-migrate
```

首次上线和每次新增迁移后都要先执行迁移，再启动新版本前端。迁移是幂等的，没有新迁移时重复执行是安全的。

### 更新版本

只修改环境变量中的 `IMAGE_TAG`，重新拉取并启动：

```powershell
docker compose --env-file docker/ghcr/.env -f docker/ghcr/docker-compose.yml pull
docker compose --env-file docker/ghcr/.env -f docker/ghcr/docker-compose.yml up -d
```

`IMAGE_TAG` 没有默认值，未填写时 Compose 会直接报错，避免误用移动标签。

### 拉取权限

- 仓库或包为 Public 时可匿名拉取；私有包需要先登录。
- 私有包登录使用个人访问令牌（PAT），至少包含 `read:packages`：

```sh
echo "<PAT>" | docker login ghcr.io -u <github-username> --password-stdin
```

Workflow 推送镜像使用内置的 `GITHUB_TOKEN`，不需要额外配置 Secret。

## 国内依赖源

- 前端 Docker 构建和 Jenkins 校验使用 `https://registry.npmmirror.com`。
- Alpine 系统包默认使用阿里云镜像，可通过 Docker 构建参数 `APK_MIRROR` 覆盖。
- Python Docker 构建与本地 uv 共用 `academy-py/pyproject.toml` 中的清华 PyPI 镜像
  `https://pypi.tuna.tsinghua.edu.cn/simple`，通过 `uv.lock` 锁定依赖。
- Python 镜像固定使用 Python `3.12.8` 和 uv `0.11.3`，以 `uv sync --locked --no-dev`
  安装运行依赖；容器直接使用项目虚拟环境启动 Uvicorn。
- Dockerfile 中的镜像版本均为明确版本，不使用 `latest`。

Python 容器默认通过 `python -m app prod` 启动，Compose 显式设置 `ACADEMY_ENV=prod`。
该模式不注册 OpenAPI Schema、Swagger UI、ReDoc 及 OAuth 文档回调路由；
`/openapi.json`、`/docs`、`/redoc` 和 `/docs/oauth2-redirect` 均返回 404。
本地需要文档时，在 `academy-py` 目录使用 `uv run --locked python -m app dev`。

生产环境请使用独立的密钥文件并修改默认账号、数据库密码、RustFS 密钥和 Better Auth 密钥。不要把真实 `.env` 文件提交到 Git。

## 服务地址

| 服务 | 地址 |
| --- | --- |
| Next.js 用户端和管理端 | <http://localhost:3000> |
| FastAPI 文档（仅本地 dev） | <http://localhost:8000/docs>；默认 Docker prod 返回 404 |
| FastAPI 健康检查 | <http://localhost:8000/api/v1/health> |
| MySQL | `localhost:3306` |
| Redis | `localhost:6379` |
| RustFS API | <http://localhost:9000> |
| RustFS Console | <http://localhost:9001> |

## 数据库变更

修改 `academy-front/db/schema.ts` 后，在前端目录生成 migration，并补齐 COMMENT：

```powershell
cd academy-front
pnpm db:generate
pnpm db:lint       # drizzle-kit 不生成 MySQL COMMENT，这里校验表/字段注释与字符集
```

每次修改 `db/schema.ts` 都必须生成迁移，并将 `drizzle/*.sql` 和 `drizzle/meta/*`
一并提交；应用不会再在启动时自动同步表结构。`pnpm db:check`（已接入 `pnpm check` 和
pre-commit）会拦住忘记生成迁移的提交。不要在生产环境使用 `drizzle-kit push`，
统一通过以下命令手动应用：

```powershell
pnpm db:migrate
```

或使用前端 Compose 的一次性迁移服务（迁移脚本在构建镜像时打包，缺少新迁移时需加 `--build`）：

```powershell
docker compose -f docker/front/docker-compose.yml run --rm --build academy-migrate
```
