# wechat-service

将 `wechat-auth-miniapp/server` 部署为集群内部服务。每个命名空间可部署一份。用 `infra` 命名空间部署后，Authelia 的 `wechat.bridge_url` 使用 `http://wechat-service.infra.svc.cluster.local:8080`。扫码结果由 Authelia 在集群内调用 `/internal/authelia/qr/consume` 领取。

Chart 创建 `ClusterIP` Service 和 Deployment。小程序公开 API 的 Traefik 路由在切流量时配置，`/internal/` 仅供集群内调用。

## 流水线

`wechat-auth-miniapp` 的 `codex/wechat-qr-auth` 分支在 `server/` 变化后运行 MySQL 8.0 测试，并发布 `ghcr.io/because-of-you/wechat-auth-miniapp:sha-<commit>` 和 `:wechat-dev`。

在小程序仓库添加 `COMPONENT_DEPLOY_TOKEN` 后，镜像发布成功会自动调用 `component` 的 `Deploy WeChat service` 工作流。凭据只需对 `because-of-you/component` 有 Actions 写权限。也可以在 `component` 手动运行这个工作流，传入小程序 Git SHA 或使用最新开发镜像。工作流按 digest 镜像到阿里云 ACR，再部署到 `infra`。如果 GHCR 包是私有的，在包设置里给 `component` 的 Actions 授予读取访问权。

在 `component` 的 `dev` 环境添加 Secret `WECHAT_DATABASE_URL` 和 `WECHAT_AUTHELIA_BRIDGE_KEY`。若云 MySQL 需要额外的 CA，再加 `WECHAT_MYSQL_SSL_CA`（PEM）。流水线复用现有的 `AUTHELIA_WECHAT_APP_ID` 变量和 `AUTHELIA_WECHAT_APP_SECRET`，以及已有的 ACR 与 Kubernetes 配置。

提交到 `component/dev` 的 Chart 改动也会触发部署。必需的 Secret 未就绪时，提交触发的运行会跳过部署，手动触发会提示缺项。

在目标命名空间准备 `wechat-service-secrets`（可通过 `existingSecret` 修改），包含以下键：

| 键 | 内容 |
| --- | --- |
| `database-url` | 云 MySQL 8.0 数据库的连接地址和专用账号凭据。服务启动时执行迁移。 |
| `wechat-app-id` | 现有小程序 AppID。 |
| `wechat-app-secret` | 现有小程序 AppSecret。 |
| `authelia-bridge-key` | 两端共享的 32 字节随机密钥，使用 64 个小写十六进制字符编码。 |

如果云数据库使用专用 CA，把 PEM 添加到这个 Secret，并设置 `mysql.caSecretKey` 指向相应键。Rust 服务默认验证 MySQL 主机名和证书。

准备好 Rust 镜像和 Secret 后，用实际镜像仓库和标签替换变量：

```sh
helm upgrade --install wechat-service ./charts/wechat-service \
  --namespace infra \
  --set-string image.repository="$WECHAT_IMAGE_REPOSITORY" \
  --set-string image.tag="$WECHAT_IMAGE_TAG" \
  --wait
```

Authelia 升级到支持对接的镜像后，在切换配置里设置 `AUTHELIA_WECHAT_BRIDGE_URL=http://wechat-service.infra.svc.cluster.local:8080`，并通过 `AUTHELIA_WECHAT_BRIDGE_KEY_FILE` 注入同一个共享密钥。
