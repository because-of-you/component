# wechat-service

将 `wechat-auth-miniapp/server` 部署为集群内部服务。每个命名空间可部署一份。用 `infra` 命名空间部署后，Authelia 的 `wechat.bridge_url` 使用 `http://wechat-service.infra.svc.cluster.local:8080`。扫码结果由 Authelia 在集群内调用 `/internal/authelia/qr/consume` 领取。

Chart 创建 `ClusterIP` Service 和 Deployment。小程序公开 API 的 Traefik 路由在切流量时配置，`/internal/` 仅供集群内调用。

## 流水线

`wechat-auth-miniapp` 的 `codex/wechat-qr-auth` 分支在 `server/` 变化后运行 MySQL 8.0 测试，并发布 `ghcr.io/because-of-you/wechat-auth-miniapp:sha-<commit>` 和 `:wechat-dev`。

在小程序仓库添加 `COMPONENT_DEPLOY_TOKEN` 后，镜像发布成功会调用 `component` 的 `Sync Images`，同步该提交的镜像到阿里云 ACR，确认两个架构后再发起 `Deploy WeChat service`。凭据只需对 `because-of-you/component` 有 Actions 写权限。如果 GHCR 包是私有的，在包设置里给 `component` 的 Actions 授予读取访问权。

手动发布时，在 `component/dev` 运行 `Sync Images` 并选择 `wechat-service`。留空 `source_sha` 会同步 GHCR 上的 `wechat-dev`，填入提交 SHA 会同步对应的 `sha-<commit>` 并更新 ACR 的 `wechat-dev` 标签。可勾选 `deploy_after_sync` 在同步后部署，也可以稍后单独运行 `Deploy WeChat service`。部署从 ACR 查找已同步的镜像，并按其 digest 更新 `infra` 的 Deployment。

流水线向 Kubernetes 提交 Deployment，Pod 通过 `secretKeyRef` 从集群中已有的 `infra/wechat-service-secrets` 取得数据库和微信凭据。GitHub Actions 无需获取这个 Secret 的内容，继续使用现有的 ACR 和 Kubernetes 连接配置。

提交到 `component/dev` 的 Chart 改动也会触发部署。请先创建 Secret。Secret 或必需键缺失时，Pod 无法启动，Helm 会在等待超时后回滚本次部署。

## 创建 Kubernetes Secret

在 `infra` 命名空间创建类型为 `Opaque` 的 `wechat-service-secrets`，包含以下键。

| 键 | 内容 |
| --- | --- |
| `database-url` | `mysql://wechat_service_app:<URL 编码后的密码>@<MySQL 内网域名>:3306/wechat_service`。服务启动时执行迁移。 |
| `wechat-app-id` | 现有小程序 AppID。 |
| `wechat-app-secret` | 现有小程序 AppSecret。 |
| `authelia-bridge-key` | 两端共享的 32 字节随机密钥，使用 64 个小写十六进制字符编码。 |
| `mysql-ca.pem` | 可选。云数据库的 CA 证书，使用 PEM 格式。配置后将 GitHub `dev` 环境的普通变量 `WECHAT_MYSQL_USE_CUSTOM_CA` 设为 `true`，让 Helm 挂载该文件。 |

可以在集群管理界面填写这些键，或在已有权限的终端执行下面的命令，把文件路径换成凭据文件的位置。命令只读取文件，实际值无需写入命令行或仓库。

```sh
kubectl -n infra create secret generic wechat-service-secrets \
  --from-file=database-url=/secure/database-url \
  --from-file=wechat-app-id=/secure/wechat-app-id \
  --from-file=wechat-app-secret=/secure/wechat-app-secret \
  --from-file=authelia-bridge-key=/secure/authelia-bridge-key
```

首次创建 Secret 后，同步镜像并运行 `Deploy WeChat service`。如果只轮换了已有 Secret 中的环境变量值，通过 `kubectl -n infra rollout restart deployment/wechat-service` 让 Pod 重新读取。Rust 服务默认验证 MySQL 主机名和证书。

手动使用 Helm 时，可以通过 `existingSecret` 指定其他 Secret。使用专用 CA 时额外传入 `--set-string mysql.caSecretKey=mysql-ca.pem`。

```sh
helm upgrade --install wechat-service ./charts/wechat-service \
  --namespace infra \
  --set-string image.repository="$WECHAT_IMAGE_REPOSITORY" \
  --set-string image.tag="$WECHAT_IMAGE_TAG" \
  --wait
```

Authelia 升级到支持对接的镜像后，在切换配置里设置 `AUTHELIA_WECHAT_BRIDGE_URL=http://wechat-service.infra.svc.cluster.local:8080`，并通过 `AUTHELIA_WECHAT_BRIDGE_KEY_FILE` 注入同一个共享密钥。
