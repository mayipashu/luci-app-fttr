# 本 fork 的分支策略

**本仓库不再同步上游。** 从 2026-11-28 起，`mayipashu/luci-app-fttr` 是
H3C HM2004-DU 固件所用的**独立维护分支**，只承载自己的修改。
冻结基点与上游 `LazuliKao/luci-app-fttr` 完全一致（`a53ed2bf`）。

## 为什么冻结

上游 `openwrt-fttr` 后端始终没修我们踩过的两个下行光口问题
（GPON 控制字严格读回比较、周期轮询失败即关下行光），前端跟着上游走没有意义。
两个仓库一起冻结，构建只认自己的 fork。后端侧详细理由见
`mayipashu/openwrt-fttr` 的 `FORK-POLICY.md`。

## 分支

| 分支 | 用途 |
|---|---|
| `package` | **构建只用这个，也是默认分支。** 完整 OpenWrt 包 |
| `main` | 前端源码（TSX）+ 包元数据模板；`package` 由它生成 |

## `package` 是生成分支，会被 CI 整目录重写

`main` 里的 `release.yml` 在 push 到 `main` 时执行 `scripts/publish-package.sh`，
该脚本执行

```
rsync -a --delete --exclude=.git dist/package/ <package worktree>/
```

**整目录覆盖** `package` 分支。所以：

- 不要在 `package` 分支手工改文件——下次发布就没了。
- 本文件的权威副本在 `main`；`package` 上的同名文件只是方便克隆后随手翻到。
- 改界面要走 `main`（源码）→ push 触发 CI 重建 `package`，不要直接动 `package`。

## 规则

1. 不再使用 GitHub 的 "Sync fork"，也不 merge 上游。
2. `package` 分支根目录必须直接是包：含 `Makefile`，且含
   `htdocs/luci-static/resources/view/fttr`。固件构建的 `diy-part1.sh`
   会校验这两项，缺任一直接 `::error` 停下，不会产出缺界面的固件。
   误把 `main` 当分支传进去（`main` 根目录没有 `Makefile`）也会被同一处拦下。

## 固件构建怎么取

构建仓库 `mayipashu/Actions-PONWRT-HM2004` 的默认值：

```
FTTR_LUCI_REPO   = mayipashu/luci-app-fttr
FTTR_LUCI_BRANCH = package
```

## 相关仓库（全部已内化，构建不再访问 `LazuliKao/*`）

- `mayipashu/openwrt-fttr@hm2004-stable` —— fttrd / fttrctl / fmcs 后端
- `mayipashu/luci-theme-fluent@main` —— Fluent 主题
- `mayipashu/rumqtt@main` —— fttrd 的 MQTT 依赖
