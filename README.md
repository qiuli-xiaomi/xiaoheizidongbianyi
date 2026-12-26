# OpenWrt 25.12.7 自动编译 — Xiaomi Mi Router CR660X (CR6608)

通过 **GitHub Actions 免费自动编译**，官方原版 OpenWrt，固件内**没有任何作者外链/推广信息**（无需付费去外链）。

## 一、固件最终参数

| 项目 | 值 |
|---|---|
| 系统 | OpenWrt **25.12.7**（内核 **6.12.122**，官方稳定版） |
| 目标平台 | **ramips / mt7621**（设备 CR6608，CR660X 系列） |
| 主机名 | `xiaohei` |
| 路由器显示型号 | `xiaohei`（LuCI 首页 / ubus 显示） |
| LAN 后台地址 | `http://192.168.3.1` |
| WiFi 名称 / 密码 | `xiaohei` / `123456aaa`（2.4G 与 5G 同名） |
| 主题 | **Vantage**（默认主题，含仪表盘） |
| 界面语言 | 简体中文（编译时**自动扫描**已选插件并安装对应翻译包） |
| 预装插件 | luci、luci-app-firewall、luci-theme-vantage、luci-app-vantage、**luci-app-passwall**、**luci-app-timedreboot**（定时重启） |
| 授权标识 | **395392372** —— 编译期写入内核身份，`uname -a` / `/proc/version` 显示 `(395392372@xiaohei)`（不是运行时伪造） |
| 软件源 | 官方 25.12.7 apk 源（固件内置，LuCI 可在线装插件） |

> **关于 openwrt.ai 软件源**：openwrt.ai（Kwrt）的源是 **opkg/ipk 格式**（已实测其仓库只有 `Packages` 索引、没有 `APKINDEX.tar.gz`），而官方 OpenWrt 25.12 已改用 **apk** 包管理器，两者不兼容，写进固件无法使用。因此 PassWall 改用其**官方源码源**在编译期直接装进固件（效果相同，开机即用）；固件自带的官方 apk 源可满足以后在线装插件的需求。

> **设备型号**：如果你的实际设备是 CR6606 / CR6609，打开 `config/seed`，把 `DEVICE` 那行换成对应型号即可（文件内有说明）。

## 二、仓库文件说明（只有 5 个文件需要关心）

| 文件 | 作用 |
|---|---|
| `.github/workflows/build.yml` | 完整自动编译流程（一般不用改） |
| `packages.txt` | **以后添加插件只修改这里**，一行一个包名 |
| `files/` | 默认网络（192.168.3.1）、WiFi、主题（Vantage）、系统设置（主机名/型号/中文） |
| `config/seed` | 编译目标、授权标识、PassWall 组件开关 |
| `feeds.extra.conf` / `local_repos.txt` | 第三方插件源（已配好 Vantage、PassWall、定时重启） |

## 三、三步开始（小白照做）

### 第 1 步：推送代码（只需一次）

1. 在 GitHub 新建仓库（建议**公开**，Actions 编译免费不限时；私有仓库一次编译约扣 100~180 分钟）
2. 在本目录打开 PowerShell 执行：

```powershell
cd D:\openwrt构建\CR660X
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

> 弹出浏览器时完成 GitHub 登录授权即可（本机已装好免安装版 Git）。
> 如果提示远程已有文件，先执行：`git pull origin main --no-rebase --allow-unrelated-histories --no-edit` 再推送。

### 第 2 步：等待自动编译

推送后 **Actions 自动开始编译**：首次约 2~3 小时（含 PassWall/Xray），之后有缓存约 40~70 分钟。
查看进度：仓库页面 → **Actions**

### 第 3 步：下载固件

编译完成 → 点击本次运行 → 页面底部 **Artifacts** 下载压缩包：

| 文件 | 用途 |
|---|---|
| `...-initramfs-kernel.bin` | 首次刷入 / 救砖 |
| `...-squashfs-sysupgrade.bin` | 已有 OpenWrt/第三方固件时升级 |
| `...-firmware.bin` | 小米原厂环境写入用 |
| `.config` | 本次完整编译配置存档 |

刷机方法参考官方 Wiki：https://openwrt.org/toh/xiaomi/xiaomi_mi_router_cr6608 （原厂固件需先解锁 SSH；已有第三方固件直接 sysupgrade）。
首次开机：网线接 LAN 口 → 浏览器打开 `http://192.168.3.1` → 用户名 `root`，默认无密码（登录后请立即设置密码）。

## 四、以后怎么加插件（依赖全自动）

**方式 A：改 packages.txt（永久预装，推荐）**

打开 `packages.txt`，加一行插件名（例如 `luci-app-openclash`），然后推送：

```powershell
cd D:\openwrt构建\CR660X
git add packages.txt
git commit -m "add luci-app-openclash"
git push
```

**方式 B：编译时临时输入（一次性）**

Actions → **Run workflow** → `extra_packages` 输入框填包名（空格分隔）→ Run。

**方式 C：插件不在官方源里**

- 标准 feed（仓库含多个插件目录）→ 加到 `feeds.extra.conf`，一行一条：`src-git 名称 仓库地址`
- 根目录直接就是插件包（根目录有 Makefile）→ 加到 `local_repos.txt`，一行一个 git 地址

**依赖与翻译**：填入包名后依赖自动编译；中文翻译包由脚本自动扫描安装，不用管。
**防白等**：包名拼错或缺源时，编译在配置阶段立刻报错并指出是哪个包。

## 五、常见问题

- **编译报“找不到插件包 xxx”**：检查拼写；第三方插件先按方式 C 加源。
- **编译失败**：Actions 日志拉到最底部看报错；改完重推即可重试。
- **想换设备型号 / 改授权号**：改 `config/seed`（文件内有注释说明）。
- **PassWall 内核**：默认已开 Xray + Geo 数据；要加 Sing-Box 等，取消 `config/seed` 中对应注释行即可。
- **想让路由器显示别的型号**：改 `files/etc/uci-defaults/99-xiaohei` 和 `files/etc/init.d/xiaohei-model` 里的 `xiaohei` 字样。
