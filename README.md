# OpenWrt 25.12.7 自动编译 — Xiaomi Mi Router CR660X (CR6608)

通过 **GitHub Actions** 免费自动编译，官方原版 OpenWrt，**固件内不含任何作者外链/推广信息**（无需付费去外链）。

## 默认参数

| 项目 | 值 |
|---|---|
| 固件版本 | OpenWrt 25.12.7（内核 6.12.122，官方稳定版） |
| 平台 / 目标 | ramips / mt7621 |
| 设备 | Xiaomi Mi Router CR6608（CR660X 系列） |
| 主机名 | `xiaohei` |
| 后台地址 | `http://192.168.3.1` |
| WiFi 名称 / 密码 | `xiaohei` / `123456aaa`（2.4G 与 5G 同名） |
| 预装插件 | luci、luci-app-firewall、**luci-theme-vantage**、**luci-app-vantage**、**luci-app-timedreboot**（定时重启） |
| root 密码 | 默认无密码，登录后台后请尽快在 系统 → 管理权 设置密码 |

> 你的设备如果实际是 CR6606 / CR6609：打开 `config/seed`，把 `DEVICE` 那行换成对应型号即可（文件内有说明）。

## 仓库文件说明

| 文件/目录 | 作用 |
|---|---|
| `.github/workflows/build-openwrt.yml` | 编译流水线（一般不用改） |
| `packages.txt` | **预装插件清单**（每行一个包名） |
| `feeds.extra.conf` | 第三方软件源 feed（如 passwall、openclash 的源） |
| `local_repos.txt` | “根目录即插件包”的仓库地址（如 timedreboot） |
| `config/seed` | 编译目标与基础配置 |
| `files/etc/uci-defaults/99-xiaohei` | 首次启动预设：主机名 / IP / WiFi |

## 使用步骤

1. **创建 GitHub 仓库**（建议公开仓库，Actions 编译时间免费；私有仓库每月有 2000 分钟额度，一次编译约 100~150 分钟）
2. **推送本目录所有文件**（在本目录打开 PowerShell）：

```powershell
cd D:\openwrt构建\CR660X
git init -b main
git add .
git commit -m "OpenWrt 25.12.7 CR6608 build config"
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

3. 推送后 **Actions 会自动开始编译**（首次约 1.5~2.5 小时，之后有缓存约 30~60 分钟）
4. 编译完成后：仓库页面 → **Actions** → 点击本次运行 → 页面底部 **Artifacts** 下载固件压缩包
   - `...-squashfs-sysupgrade.bin`：已有 OpenWrt/第三方固件时升级用
   - `...-initramfs-kernel.bin`：首次刷入/救砖用
   - `...-firmware.bin`：小米原厂环境写入用
   - 同时附带本次编译的 `.config`（完整配置存档）

## 后续加插件的三种方式（依赖全部自动编译）

**方式 A：改文件（永久预装，推荐）**
编辑 `packages.txt`，加一行插件名，然后推送：

```powershell
git add packages.txt
git commit -m "add luci-app-xxx"
git push
```

**方式 B：编译时临时输入（一次性）**
GitHub 仓库 → Actions → **Run workflow** → 在 `extra_packages` 输入框填包名（空格或逗号分隔），点 Run。例如：

```
luci-app-passwall luci-app-openclash luci-app-store
```

**方式 C：插件不在官方源里时**
- 标准 feed（仓库里有 `feeds/` 结构或含多个插件目录）→ 加到 `feeds.extra.conf`，格式 `src-git 名称 仓库地址`
- 仓库根目录直接就是插件包（根目录有 Makefile）→ 加到 `local_repos.txt`，一行一个 git 地址

**依赖处理**：填入包名后，编译系统会自动解析并编入全部依赖，无需手动填依赖包。
**校验**：若包名拼写错误或源未添加，编译会在配置阶段直接报错并提示是哪个包找不到（不会白等两小时）。

## 常见问题

- **编译报“找不到插件包 xxx”**：检查拼写；第三方插件先按方式 C 加源。
- **编译失败**：Actions 日志拉到最底部看报错；改 `packages.txt` 重推即可重试。
- **想换设备型号**：改 `config/seed`（见文件内注释）。
- **刷机方法**：参考官方 Wiki <https://openwrt.org/toh/xiaomi/xiaomi_mi_router_cr6608>（原厂固件需先获取 SSH/解锁，已有第三方固件可直接 sysupgrade）。
