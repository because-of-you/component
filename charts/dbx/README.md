# DBX

这个 Chart 使用 DBX 官方容器镜像部署单实例 DBX Web。DBX 当前没有发布官方 Helm Chart，因此本仓库维护
Deployment、ClusterIP Service、PVC 和可选的 Traefik IngressRoute；如果上游以后发布官方 Chart，可以将
本 Chart 改为 wrapper dependency，同时保留环境 values 和 Authelia 集成。

## 默认行为

- 官方镜像：`t8y2/dbx:0.6.83`
- 单副本 `Deployment`，更新策略为 `Recreate`
- `ClusterIP` Service，容器端口 `4224`
- `/app/data` 使用 `ReadWriteOnce` PVC 持久化
- NetworkPolicy 默认关闭，dev 中只允许 `traefik` 命名空间访问 Web 端口
- IngressRoute 默认关闭
- 原生 Streamable HTTP MCP（`/mcp`）默认关闭，仅在显式配置 `mcp.http` 时启用
- DBX 自身密码默认保留，避免独立安装时意外暴露无认证实例

DBX 将连接配置、查询历史和其他应用状态写入 `/app/data/dbx.db`，服务器备份写入 `/app/data/backups`。
升级或卸载前应备份 PVC；不要让多个 Pod 同时挂载并写入同一数据目录。

## dev 环境

dev 使用固定版本的 DBX 官方镜像、域名 `https://db.acitrus.cn`，并将整个 IngressRoute 挂载到
`infra/authelia-forwardauth`。由于入口已经由 Authelia 保护，dev 设置：

```yaml
config:
  disablePassword: true
```

这会向容器传入 `DBX_DISABLE_PASSWORD=1`，避免 Authelia 登录后再次出现 DBX 密码页。不得为 `/api`、静态资源
或认证路径创建绕过 ForwardAuth 的第二条公网路由。Service 必须保持 `ClusterIP`。

dev 同时启用 NetworkPolicy，仅允许 `traefik` 命名空间访问 DBX Web 端口，避免集群内其他 Pod 通过 ClusterIP
绕过 Authelia。该策略不限制 DBX 的出站数据库连接。

当前 Authelia 规则允许 `admin` 和 `dbx_mcp` 组访问。Authelia 只负责入口授权；DBX 不会依据
`Remote-User` 或 `Remote-Groups` 提供多用户 RBAC。需要保证数据库只读时，必须让 DBX 使用数据库原生只读账号。

### Codex 使用服务令牌

发布支持服务令牌的 WeChat 服务、小程序和 Authelia 镜像后，在小程序的「我的 → 服务令牌」创建令牌，组名填写 `dbx_mcp`。
通过本地进程环境提供 `DBX_WEB_HEADERS`，值为 `{"Authorization":"Bearer <服务令牌>"}`，并在 Codex 中配置 DBX 的 stdio Web 模式。

```toml
[mcp_servers.dbx-web]
command = "dbx-mcp-server"
env_vars = ["DBX_WEB_HEADERS"]

[mcp_servers.dbx-web.env]
DBX_WEB_URL = "https://db.acitrus.cn"
DBX_MCP_ALLOW_WRITES = "0"
```

如果使用 DBX Desktop 安装的原生 MCP，可将 `command` 改为该 `dbx-mcp` 的绝对路径。令牌适用的域名和路径由 Authelia 组规则决定。

### 原生 Streamable HTTP MCP（HTTP 服务）

DBX Web 的「设置 → MCP → 接入方式 → HTTP 服务」对应 DBX 原生 Streamable HTTP MCP（`/mcp`），
与上一节的 `dbx-mcp-server` stdio Web 模式是两条独立通道；保持 stdio 模式不需要启用该页面。

页面管理 MCP 只允许在设置过 DBX 自身 Web 登录密码的实例上使用。dev 使用 `disablePassword: true`，
因此 DBX 会禁用页面上的开关（页面提示“演示模式不可用”只是该条件的统一文案），必须通过部署环境变量配置：

- `DBX_WEB_MCP_TOKEN`：来自 `mcp.http.tokenSecretName` / `mcp.http.tokenSecretKey` 指向的 Kubernetes Secret
- `DBX_WEB_MCP_ALLOWED_HOSTS`：来自 `mcp.http.allowedHosts`，必须与客户端请求的 `Host` 一致
- `DBX_WEB_MCP_ALLOWED_ORIGINS`：来自 `mcp.http.allowedOrigins`，可选，仅浏览器类 MCP 客户端需要

dev 配置：

```yaml
mcp:
  http:
    enabled: true
    tokenSecretName: dbx-secrets
    tokenSecretKey: web-mcp-token
    allowedHosts:
      - db.acitrus.cn
```

部署工作流从 GitHub `dev` Environment 的 Secret `DBX_WEB_MCP_TOKEN` 同步到 `app/dbx-secrets` 的
`web-mcp-token` 键，并在部署后重启 `deployment/dbx` 以加载最新值。该 Secret 填写的值就是小程序
「我的 → 服务令牌」生成的 `dbx_mcp` 组服务令牌：Authelia ForwardAuth 先校验服务令牌和组规则，
通过后原始 `Authorization: Bearer ...` 头继续转发给 DBX，DBX `/mcp` 再与 `DBX_WEB_MCP_TOKEN` 比对。
两层各认各的凭证，因此必须把同一个服务令牌同时配置为 DBX 的 MCP Token；否则只带服务令牌会被 DBX 返回 401，
只带 DBX 随机 Token 会被 Authelia 拒绝。部署后 DBX 页面应显示 HTTP 服务已启用、Token 来源为
`environment`（部署管理，只读，不回显 Token）。

客户端直接使用 Streamable HTTP 端点，不再需要本地 `dbx-mcp-server`：

```toml
[mcp_servers.dbx-web]
url = "https://db.acitrus.cn/mcp"
bearer_token_env_var = "DBX_SERVICE_TOKEN"
```

本地环境变量 `DBX_SERVICE_TOKEN` 填同一个服务令牌（也可用 `http_headers` 手写 `Authorization` 头）。

注意：

- 不要为 `/mcp` 增加绕过 `infra/authelia-forwardauth` 的路由或规则，继续启用现有 NetworkPolicy。DBX 内的令牌副本不感知服务令牌的过期或撤销，依赖 Authelia 在入口实时拒绝。
- DBX 只支持一个静态 MCP Token，且配置后页面只读。服务令牌续期或轮换后，更新 GitHub Secret `DBX_WEB_MCP_TOKEN`，再手动触发 `Deploy Dev` 工作流（component 选择 `dbx`）同步 Secret 并重启 Pod。
- `DBX_WEB_MCP_TOKEN` 不能包含空白字符；配置了 Token 时必须同时配置 `allowedHosts`，否则 DBX Web 启动失败。

## 渲染与部署

```bash
helm lint charts/dbx -f environments/dev/dbx/values.yaml
helm template dbx charts/dbx --namespace app -f environments/dev/dbx/values.yaml
helmfile -e dev template --selector name=dbx --skip-deps
helmfile -e dev apply --selector name=dbx
```

独立 OCI 安装时必须显式决定使用 DBX 密码还是可信的外部认证代理。例如启用 Authelia 时：

```bash
helm upgrade --install dbx oci://ghcr.io/because-of-you/charts/dbx \
  --version 0.0.0-dev \
  --namespace app \
  --create-namespace \
  -f values.yaml
```
