# New API 自定义开发与部署

这套文件与官方部署示例分开维护，复用根目录 Dockerfile，不修改 New API 核心行为。
默认用于一台 Linux 服务器上的全新安装：New API + PostgreSQL 15 + Redis 7。
可选 Caddy 2 提供自动 HTTPS，已有反向代理也可接入。

如果服务器已经运行 New API，先备份并确认原数据库、数据卷、SESSION_SECRET 和插件版本。
沿用原安装请看第 2 节的「已有 Compose 服务」，只叠加 `compose.image.yaml`。
第 3 至 5 节适用于新安装，会创建独立的 Compose 项目和数据卷，不会自动继承原数据。

## 1. 本地二次开发

本 fork 使用 `custom` 分支开发，`origin` 指向个人仓库，`upstream` 指向 QuantumNous/new-api。

在仓库根目录运行开发后端，再启动前端：

```bash
docker compose -f docker-compose.dev.yml up -d --build
cd web
bun install --frozen-lockfile
bun run dev -- --port 5173
```

浏览器访问 http://localhost:5173。修改 Go 代码后，在仓库根目录重建后端：

```bash
docker compose -f docker-compose.dev.yml up -d --build new-api
```

开发 Compose 有示例密码，仅供可信本机环境使用。生产环境使用本目录的配置。

## 2. 配置 GitHub 并发布镜像

1. 打开 [fork 的 Actions 页面](https://github.com/TimLuo465/new-api/actions)，按提示启用工作流。
2. 在 Settings > Actions > General 确认允许使用 `actions/*`、`oven-sh/setup-bun` 和 `docker/*`，
   并允许发布任务申请 `packages: write`。流程使用自动提供的 `GITHUB_TOKEN` 登录 GHCR，
   无需新增 Docker Hub Secrets、发布用 PAT 或服务器密钥，也不用把仓库默认权限设为读写。
3. 把 `.github/workflows/ci.yml`、`.github/workflows/custom-image.yml`、`.dockerignore`
   和本目录的部署模板一起提交，在 `custom` 分支执行 `git push origin custom`。不要提交生产 `.env`。
4. 打开这次提交的 **Publish custom New API image**。先运行后端 `go vet`、编译和测试、
   前端类型检查和测试、三种 Compose 配置校验。全部通过后，使用同一提交和根目录 Dockerfile
   分别构建 `linux/amd64`、`linux/arm64`，发布并检查双架构镜像。Docker 拉取时自动匹配架构。
5. 在该次运行的 Summary 中找到 `NEW_API_IMAGE=ghcr.io/timluo465/new-api@sha256:...`，
   这是两个架构共用的固定引用。生产部署以此为准，保留上一个可用值用于回退。

每次向**包含这套工作流的分支**推送都会检查该次 push 的最后一个提交，并发布独立的版本标签
`custom-<提交 SHA>-<运行 ID>-<尝试次数>`。不要选带 `-amd64` 或 `-arm64` 后缀的中间标签。
仅 `custom` 分支在发布时仍为最新的提交会更新 `ghcr.io/timluo465/new-api:custom`，可用于测试环境快速拉取。
PR 事件只跑原有 CI，不发布镜像。删除分支和推送 Git tag 不触发此自定义发布流程。
`main` 可继续跟踪上游。自动 push 不要求更改默认分支；只有默认分支也有该工作流时才会出现手动运行入口。
Actions 不连接生产服务器，部署及第 6 节验收由你在服务器执行。

镜像默认可能是私有包。二选一：

- 允许公开拉取：在 GitHub 个人主页 Packages > new-api > Package settings 中将包设为 Public。
  这会公开镜像内容，仅在你确实愿意公开时操作。
- 保持私有：创建有 `read:packages` 权限且能访问该包的 Personal access token (classic)，
  在服务器执行 `docker login ghcr.io -u TimLuo465`，交互输入这个 token。
  不要把 token 写进 Compose、`.env`、Git 或命令行参数。组织启用 SSO 时还需授权该 token。

如果发布提示包写入权限不足，检查包的 Manage Actions access 是否允许此 fork 仓库写入。
官方 Docker Hub 发布工作流保留原样，不要用它们发布本 fork 的自定义镜像。

### 已有 Compose 服务：只更新镜像

适用于服务名为 `new-api`、已经用 Compose 运行的服务器。将 `compose.image.yaml` 放到原部署目录。
保留原来的 `.env`、项目名、数据库及挂载，**不要**用本目录的 `.env.example` 覆盖现有环境。
在原 `.env` 中新增或更新 Summary 给出的 `NEW_API_IMAGE=...` 一行。不要在 shell 里另行导出同名变量。

下面假设原命令使用 `docker-compose.yml`。如原来还有其他 `-f`、`-p` 或 `--env-file` 参数，
全部保留，在原有文件最后追加 `-f compose.image.yaml`。后续操作也始终使用同一组参数。

```bash
dc() { docker compose -f docker-compose.yml -f compose.image.yaml "$@"; }
dc config --quiet
dc config --images new-api
dc ps new-api
```

首次切换前，确认输出的镜像是目标 digest，`dc ps` 显示的是原容器。记录旧镜像的固定引用，
备份数据库和持久化数据，在测试环境完成验证后再执行：

```bash
dc pull new-api && dc up -d --no-deps --wait --wait-timeout 300 new-api
dc ps new-api
dc logs --tail=100 new-api
```

访问实际站点的 `/api/status` 确认 `success` 为 `true`，并复测登录、关键 API 和流式响应。
后续更新只需更换 `.env` 的 `NEW_API_IMAGE` 再执行上面的命令。新开终端需重新定义 `dc`。
只拉取镜像不会更新已运行的容器。更新会短暂重建应用，不删除卷，也不会重建运行中的数据库或 Redis。
回退前先确认数据库迁移和插件兼容性，见第 7 节。不要执行 `docker compose down -v`。

## 3. 准备服务器与部署目录

1. 安装 Docker Engine 和支持 `up --wait` 的 Compose 插件，确认下列命令可用：

   ```bash
   docker version
   docker compose version
   ```

2. 将你的域名 A 记录指向服务器。只有服务器实际支持 IPv6 时才配置 AAAA 记录。
3. 使用 Caddy 时，开放 TCP 80/443；UDP 443 可选，用于 HTTP/3。确保 80/443 没有被其他程序占用。
   不需要开放 3000、5432、6379。服务器需要能访问 GHCR、Docker Hub 和证书签发服务。
4. 在本地提交并推送之后，通过你已有的 SSH/HTTPS 凭据在服务器获取代码：

   ```bash
   git clone --branch custom --single-branch git@github.com:TimLuo465/new-api.git
   cd new-api/deploy/custom
   cp .env.example .env
   chmod 600 .env
   ```

本目录也可以单独放到 `/opt/new-api`，只需要 Compose 文件、Caddyfile 和你配置的 `.env`；
服务器运行的是构建好的镜像，不需要安装 Go、Bun，也不需要现场编译。
始终在同一目录并保持相同 `COMPOSE_PROJECT_NAME`，否则会使用另一组数据卷。

## 4. 填写服务器上的 .env

编辑 `.env`，至少配置下表。不要执行 `source .env`，由 Compose 读取文件即可。

| 变量 | 填写方法 |
| --- | --- |
| `NEW_API_IMAGE` | 第 2 节工作流 Summary 给出的完整 digest 引用 |
| `POSTGRES_IMAGE` | 选定 PostgreSQL 15 镜像的 digest 引用 |
| `REDIS_IMAGE` | 选定 Redis 7 镜像的 digest 引用 |
| `CADDY_IMAGE` | 使用 Caddy 时填写选定 Caddy 2 镜像的 digest 引用 |
| `POSTGRES_PASSWORD` | 独立生成的随机十六进制密码 |
| `REDIS_PASSWORD` | 另一个独立生成的随机十六进制密码 |
| `SESSION_SECRET` | 再独立生成一个随机值，首次配置后持续保留 |
| `PUBLIC_ORIGIN` | 例如 `https://api.your-domain.com`，无结尾斜杠和路径 |
| `APP_DOMAIN` | 使用 Caddy 时填写 `api.your-domain.com`，不含协议和路径 |

分别执行三次 `openssl rand -hex 32`，将三个不同结果用于密码和会话密钥。
不使用含 `@`、`:`、`/` 等字符的密码，避免连接 URL 的转义问题。
已有数据库的数据卷不会因为你修改 `.env` 中的 POSTGRES_PASSWORD 而自动修改数据库密码，
密码轮换必须同步处理数据库中的角色密码。不要在升级时重新生成 SESSION_SECRET。

获取固定基础镜像引用，以下版本族用于首次选型，部署配置最终填写 digest：

```bash
docker pull postgres:15-alpine
docker image inspect postgres:15-alpine --format '{{index .RepoDigests 0}}'
docker pull redis:7-alpine
docker image inspect redis:7-alpine --format '{{index .RepoDigests 0}}'
docker pull caddy:2-alpine
docker image inspect caddy:2-alpine --format '{{index .RepoDigests 0}}'
```

将三个输出分别填入 POSTGRES_IMAGE、REDIS_IMAGE、CADDY_IMAGE。
审核对应版本的发布说明并验证后再上线；固定 digest 不会自动更新，后续需主动跟进安全修复。
不要将 PostgreSQL 改成新主版本后直接挂载原数据卷。

默认 `PROXY_SUBNET=172.30.98.0/24`，Caddy 地址和 TRUSTED_PROXIES 都是 `172.30.98.2`。
`PROXY_DYNAMIC_RANGE=172.30.98.128/25` 用于动态分配，避开 Caddy 固定 IP。
若网段与宿主机、VPN 或已有 Docker 网络冲突，选择一个空闲私网网段，同时修改这四个值，
确保固定 PROXY_IP 属于 PROXY_SUBNET 且不在 PROXY_DYNAMIC_RANGE 内。

`.env` 已被 Git 和 Docker 构建上下文排除。服务器管理员仍可通过容器检查访问环境变量，
因此还应限制 Docker 权限、保护备份文件，并且不要将完整 `docker compose config` 输出发到公共渠道。

## 5. 启动部署

以下命令在 `deploy/custom` 中运行，使用 Caddy 提供 HTTPS：

```bash
dc() { docker compose --env-file .env -f compose.yaml -f compose.https.yaml "$@"; }
dc config --quiet
dc pull
dc run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
dc up -d --wait --wait-timeout 300
dc ps
dc logs --tail=100 new-api caddy
```

`dc` 是当前 Bash 会话的函数，新开终端时需要重新定义。
`config --quiet` 检查配置且不输出密码。必填变量缺失时会报错，请填好后再启动。
Compose 的等待成功仅表示容器已运行或健康，不保证 DNS 和公网证书已经验证成功。
如果 300 秒内未启动成功，先检查日志和磁盘、网络、数据库连接，不要删除数据卷尝试修复。

已有 HTTPS 反向代理时，省略 Caddy 文件，改用：

```bash
dc() { docker compose --env-file .env -f compose.yaml "$@"; }
dc config --quiet
dc pull
dc up -d --wait --wait-timeout 300
```

将现有代理的上游指向宿主机 `127.0.0.1:3000`，支持 SSE 流式传输和 WebSocket 升级，
关闭响应缓冲并设置足够的读取超时；HTTP_PORT 改动时同步修改上游端口。
这条路径适用于宿主机上运行的代理，容器里的 `127.0.0.1` 不指向宿主机。
容器代理应接入对应 Compose 网络并使用 `new-api:3000`。
将 TRUSTED_PROXIES 改为 New API 实际看到的代理来源 IP/CIDR，仅信任必要的代理地址。
新配置默认要求通过 PUBLIC_ORIGIN 对应的 HTTPS 地址访问，不能直接用 HTTP 面板登录验收。

## 6. 首次验收

1. 访问 PUBLIC_ORIGIN，确认浏览器证书可信且 `/api/status` 返回成功。
2. 完成初始化向导，创建管理员，确认登录、刷新页面、退出、重新登录正常。
3. 添加一个授权的上游渠道，配置模型和价格，执行渠道测试。
4. 创建 New API 令牌，验证 `/v1/models`，执行一个普通请求和一个流式请求。
5. 使用 WebSocket 的业务需单独验证升级和连接持续性。检查本次改动涉及的其他业务与插件。
6. 重建应用容器后确认账号和配置保留，并在隔离环境验证备份恢复。完成后再接入正式流量。

数据分别保存在项目命名的 app_data、app_logs、pg_data、redis_data 卷中，
启用 HTTPS 时还包含 caddy_data、caddy_config。
`docker compose down -v` 会删除这些卷，不能将它作为更新或重启命令。

## 7. 升级、备份与回退

在测试环境先验证新镜像。正式升级前安排维护窗口，在同一目录重新定义第 5 节 dc 函数。
以下是 Caddy 部署的停写备份示例；已有代理时，先在现有代理上进入维护状态，并省略 caddy 命令。

```bash
umask 077
backup_dir="backups/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$backup_dir"
cp .env "$backup_dir/deployment.env"
cp compose.yaml compose.https.yaml Caddyfile "$backup_dir/"
dc stop caddy new-api redis
dc exec -T postgres pg_dump -U newapi -d new-api -Fc > "$backup_dir/new-api.dump"
dc cp new-api:/data "$backup_dir/app-data"
dc cp new-api:/app/logs "$backup_dir/app-logs"
dc cp redis:/data "$backup_dir/redis-data"
dc cp caddy:/data "$backup_dir/caddy-data"
dc cp caddy:/config "$backup_dir/caddy-config"
```

逐条确认命令成功，并验证备份可读、可恢复，再继续更新。备份失败应停止升级，查明原因。
备份含密码、业务数据、Redis 状态和证书私钥，须加密保存到服务器之外并限制访问。
备份期间禁止其他程序写入数据库；多实例部署必须先停止全部写入者。

记录旧 NEW_API_IMAGE 和外部/运行时插件版本，在 `.env` 中只更新 NEW_API_IMAGE。
上面停写备份后，需一并重新启动停止的服务：

```bash
dc config --quiet
dc pull new-api
dc up -d --wait --wait-timeout 300
```

若已用其他方式完成备份且依赖服务都在运行，只更新应用即可，使用第 5 节定义的 `dc`：

```bash
dc config --quiet && dc pull new-api && dc up -d --no-deps --wait --wait-timeout 300 new-api
dc ps new-api
```

重新执行验收。镜像构建结果记录自定义提交、上游共同基线和仓库内任务插件文件版本；
外部安装或运行时更新的插件需要自行记录并备份。

回退前确认数据库 schema、Redis 状态和插件兼容旧代码。只有确认兼容时才恢复旧 NEW_API_IMAGE 并重建。
如果迁移不向后兼容，必须在维护窗口内恢复升级前备份，包括数据库、所需应用数据和插件状态；
不要假定切回旧镜像即可回退。先在隔离项目/服务器验证恢复，再切回流量。
恢复业务后删除临时维护入口，并检查流式响应和登录状态。

## 8. 同步官方

在本地仓库根目录确认工作区干净后获取官方提交：

```bash
git status --short --branch
git fetch upstream --tags
git switch custom
git merge upstream/main
```

也可以将 `upstream/main` 替换为已审核的官方发布标签。解决冲突，按 AGENTS.md 执行对应验证，
确认迁移说明后再推送。共享 custom 分支不使用强制推送。同步后继续使用自定义发布流程。

## 参考

- https://docs.docker.com/compose/
- https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images
- https://caddyserver.com/docs/running
- https://github.com/QuantumNous/new-api
