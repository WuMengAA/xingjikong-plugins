# 星集控官方插件目录（GitHub 下载源）

- 目录真源：`registry.json`（客户端 `pluginmarket::defaultGithubRegistryUrl()` 默认拉取）
- 下载源：条目 `downloadUrl` 只允许 GitHub Release 附件，客户端自动加 `gh-proxy.com` 镜像候选并保留 GitHub 原址兜底
- 安装前强制校验 `sha256` 与 `size`，不通过拒装
- 新插件条目放 `plugins/<id>/entry.json` 并合并进 `registry.json`
