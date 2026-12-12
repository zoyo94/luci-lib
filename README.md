# luci-lib
`git clone --recurse-submodules --depth=1 https://github.com/zoyo94/luci-lib.git`

# 包含这些玩意:
```bash
git submodule add -f --depth 1 https://github.com/sbwml/luci-app-mosdns.git luci-app-mosdns
git submodule add -f --depth 1 https://github.com/gdy666/luci-app-lucky.git luci-app-lucky
git submodule add -f --depth 1 https://github.com/jerrykuku/luci-theme-argon.git luci-theme-argon
git submodule add -f --depth 1 https://github.com/jerrykuku/luci-app-argon-config.git luci-app-argon-config
git submodule add -f --depth 1 https://github.com/animegasan/luci-app-quickstart.git luci-app-quickstart
git submodule add -f --depth 1 https://github.com/destan19/OpenAppFilter.git
git submodule add -f --depth 1 https://github.com/stevenjoezhang/luci-app-adguardhome.git
git submodule add -f --depth 1 https://github.com/kenzok8/openwrt-daede.git openwrt-daede
git submodule add -f --depth 1 https://github.com/Tokisaki-Galaxy/luci-app-tailscale-community.git luci-app-tailscale-community
git submodule add -f --depth 1 https://github.com/sirpdboy/luci-app-netwizard.git luci-app-netwizard
git submodule add -f --depth 1 https://github.com/lisaac/luci-app-dockerman.git luci-app-dockerman
git submodule add -f --depth 1 https://github.com/lisaac/luci-lib-docker.git luci-lib-docker
git submodule add -f --depth 1 https://github.com/timsaya/luci-app-bandix.git luci-app-bandix
git submodule add -f --depth 1 https://github.com/timsaya/openwrt-bandix.git openwrt-bandix
git submodule add -f --depth 1 https://github.com/huladabang/luci-theme-maofan.git luci-theme-maofan
git submodule add -f --depth 1 https://github.com/sbwml/luci-app-openlist2.git luci-app-openlist2
git submodule add -f --depth 1 https://github.com/lmq8267/luci-app-uugamebooster.git luci-app-uugamebooster
git submodule add -f --depth 1 https://github.com/nikkinikki-org/OpenWrt-nikki.git OpenWrt-nikki
```
#  添加子模块（不指定分支）

`git submodule add --force --depth 1 https://github.com/vernesong/OpenClash.git openclash`

# 进入子模块目录
`cd openclash`

# 设置远程跟踪分支并切换到dev
```bash
git config remote.origin.fetch "+refs/heads/dev:refs/remotes/origin/dev"
git fetch --depth=1 origin dev
git checkout -b dev origin/dev
```
# 通常我用的 opkg源
```
src/gz kiddin9 https://dl.openwrt.ai/packages-24.10/aarch64_generic/kiddin9
src/gz routing https://dl.openwrt.ai/packages-24.10/aarch64_generic/routing
src/gz packages https://dl.openwrt.ai/packages-24.10/aarch64_generic/packages
src/gz luci https://dl.openwrt.ai/packages-24.10/aarch64_generic/luci
src/gz base https://dl.openwrt.ai/packages-24.10/aarch64_generic/base
src/gz base2 https://mirror-03.infra.openwrt.org/releases/23.05.0/packages/aarch64_generic/base
src/gz Openwrt_luci https://op.dllkids.xyz/packages/aarch64_generic
```
