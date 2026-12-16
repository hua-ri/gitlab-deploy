# gitlab-deploy

使用 Helmfile 在 Kubernetes 的 `gitlab` Namespace 部署 GitLab，以及独立的 PostgreSQL、Redis 和 MinIO。

当前 values 面向 `pops-dev` 测试集群，复用已有 `nginx` IngressClass 和 `local` StorageClass。其他集群使用前需调整域名、IngressClass、StorageClass、镜像源和资源规格。

## 组件版本

| 组件 | Chart | 应用版本 |
|---|---:|---:|
| GitLab | 10.6.5 | 19.6.4 |
| PostgreSQL | 17.1.2 | 17.6.0 |
| Redis | 19.6.4 | 7.2.5 |
| MinIO | 17.0.21 | 2025.7.23 |

## 目录

```text
gitlab-deploy/
├── helmfile-gitlab.yaml.gotmpl
├── environments/test/gitlab/
│   ├── gitlab-values.yaml
│   ├── minio-values.yaml
│   ├── postgresql-values.yaml
│   └── redis-values.yaml
└── vendor/gitlab/
    ├── gitlab-10.6.5.tgz
    ├── minio-17.0.21.tgz
    ├── postgresql-17.1.2.tgz
    └── redis-19.6.4.tgz
```

## 使用

先创建 `gitlab` Namespace，以及 `gitlab-root-password`、`gitlab-postgresql`、`gitlab-redis`、`gitlab-minio`、`gitlab-object-storage` 和 `gitlab-tls` Secret。Secret 名称和 key 必须与 values 中的引用一致。

不要提交密码、Token、CA 私钥、TLS 私钥或真实对象存储连接信息。`.run/` 已排除在 Git 之外。

```bash
helmfile --kube-context=pops-dev \
  -f helmfile-gitlab.yaml.gotmpl template

helmfile --kube-context=pops-dev \
  -f helmfile-gitlab.yaml.gotmpl sync --enable-live-output
```

升级前检查差异：

```bash
helmfile --kube-context=pops-dev \
  -f helmfile-gitlab.yaml.gotmpl diff
```

## 清理

以下操作会永久删除 GitLab 数据，执行前必须完成备份：

```bash
helmfile --kube-context=pops-dev \
  -f helmfile-gitlab.yaml.gotmpl destroy \
  --skip-charts --deleteWait --deleteTimeout 600

kubectl --context=pops-dev delete namespace gitlab \
  --wait=true --timeout=5m
```

删除 Namespace 会删除其中的 PVC。动态 PV 是否删除底层云盘取决于其回收策略，清理后必须单独检查。

## 文档

- [部署指南](https://www.feishu.cn/wiki/KQO8wSxAEiAaHLkxIwBcS8WZnah)
- [清理指南](https://www.feishu.cn/wiki/IbqLwhsRgiLet7kQMdscKOA8nzg)
