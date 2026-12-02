# 本 fork 的分支策略

**本仓库跟随上游，不保存本地改动。**

> 历史说明：2026-11-28 ~ 2026-12-03 曾冻结上游（理由见后端仓库
> `mayipashu/openwrt-fttr` 的 `FORK-POLICY.md`）。冻结期间错过了上游
> 多个新功能（FTTR 下行桥接配置与展示、ACS 连接请求状态、拓扑客户端
> 观察与搜索、更多密码交换方式等）。2026-12-03 起**解除冻结**。

## 为什么可以完全跟上游

本仓库承载的是 LuCI 前端，本身不包含固件构建所需的后端补丁。我们踩过的
下行光口问题全部在后端 `mayipashu/openwrt-fttr`（Rust 部分），与本仓库无关。
所以前端不需要承载任何本地修补，直接镜像上游最省事。

## 分支

| 分支 | 用途 |
|---|---|
| `main` | 前端源码。**与上游 `LazuliKao/luci-app-fttr@main` 保持一致。** |
| `package` | **构建只用这个。** 由 `main` 经 CI（`release.yml` → `pnpm package:generate`）自动生成的完整 OpenWrt 包 |

`package` 是 orphan + force-push 生成的分支，**不要手工改**，改动会丢。

## 同步上游

```sh
git fetch upstream main                 # upstream = https://github.com/LazuliKao/luci-app-fttr
git checkout main && git merge upstream/main
git push origin main                    # 推送后 CI 自动重建 package
```

不想等 CI 时，也可以直接把 `package` 对齐上游已发布的分支：

```sh
git fetch upstream package
git checkout -B package upstream/package
git push -f origin package
```

## 固件构建怎么取

构建仓库 `mayipashu/Actions-PONWRT-HM2004` 的默认值：

```
FTTR_LUCI_REPO   = mayipashu/luci-app-fttr
FTTR_LUCI_BRANCH = package
```

如需跳过 fork 直接跟上游，把 `FTTR_LUCI_REPO` 环境变量指到
`LazuliKao/luci-app-fttr` 即可（`diy-part1.sh` 支持该覆盖）。

## 契约测试

后端仓库 `mayipashu/openwrt-fttr` 的 `FTTR API contract` workflow 会
checkout 本仓库的 `main` 分支跑 `pnpm check`，并要求后端的
`cargo fmt --check` / `cargo test` / 各 feature 组合 `cargo check` 全绿。
本仓库 `main` 太旧不会有影响（它只跑前端自己的 lint/test），但**后端
改了 `fttr/src/**` 时务必先跑 `cargo fmt --all`**，否则那个 workflow 会红。

## 相关仓库

- `mayipashu/openwrt-fttr@hm2004-stable` —— fttrd / fttrctl / fmcs 后端
  （跟随上游 + 三条本地光口修复）
- `mayipashu/rumqtt@main` —— fttrd 的 MQTT 依赖
