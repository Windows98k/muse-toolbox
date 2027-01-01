# 候选清单

还没进库的工具。符合进库标准（真在用、能独立跑、有用法和撤销办法）并验证通过后，再正式入库。

## c-drive-cleanup — C 盘清理（Windows）

- 作用：清理 C 盘，脚本 `clean_c_drive.ps1` + `run_clean.bat`
- 状态：待验证 —— 第一轮已清约 10GB；第 [5] 步（DriverStore 旧 NVIDIA 驱动清理，只留最新）待确认
- 入库条件：第 [5] 步验证通过后入库

## windows-security-check — Windows 一键安全检查

- 作用：只读检查非微软服务、开机自启、计划任务、监听端口、Defender 排除名单、本地账号、远程桌面状态，结果存桌面文本文件；`安全检查.ps1` + 自动提权的 bat
- 状态：待验证 —— 2026-12-26 首版在惠普上跑过（非管理员读不到 Defender 排除名单），已改自动提权版，提权版重跑结果未回报
- 入库条件：提权版在真机重跑确认结果完整后入库；入库前再核 bat 里 ps1 文件名的编码写法

## 已入库记录

- 2026-11-23：`faq/windows-local-ai.md` — Windows 本地 AI 与 Python 实测问答（pip 代理报错、llama-cpp-python CUDA 轮子、Ollama 看图模型、.bat 中文乱码），四条均在真机上验证通过
- 2026-11-30：`faq/router-bridge.md` — 光猫改桥接 + 双路由器实测问答（桥接配置、PPPoE 密码报错、测速 100M 瓶颈、双路由分频段、600M 宽带换设备），五条均在真实家庭网络上验证通过
- 2026-12-01：`xiaomi-debloat/FAQ.md` — 小米精简常见问题 2 条（SystemHelper 报 only root 才能删、恢复时报 Unknown command: install-existing），均来自真实 GitHub issue 报错并核实；同时更新 `xiaomi-debloat/README.md` 说明 SystemHelper 报错的跳过办法
- 2026-12-07：`faq/thinkpad-t420s-linux-mint.md` — ThinkPad T420s 装 Linux Mint 22.3 实测问答（机械硬盘安装、7260 白名单、mSATA/WWAN 槽、摄像头 uvcvideo 重载、Hiddify VPN 模式、装机配置清单），六条均在 T420s 真机上验证通过；同时修复根 README：2026-12-01 的一次更新误删了整个「实测问答」目录，本次已恢复并补上三条链接
- 2026-12-14：`faq/thinkpad-w500-linux-mint.md` — ThinkPad W500 复活装 Linux Mint 22.3 实测问答（散热器 FRU 选型与满载温度、Clash Verge v1 内核、CMOS 电池更换与 0271、双显卡取舍、音量键无信号、Xfce 缩放方向、Thunar 删除确认），七条均在 W500 真机上验证通过（CMOS 存住设置待下次断电开机复验，文中已注明）
- 2026-12-21：`faq/home-media-openlist-navidrome.md` — 老笔记本做家庭媒体中转实测问答（OpenList 挂夸克给 Apple TV VidHub、Cookie 驱动绕扫码设备超限、Navidrome 管音频、扫描未完成别误判、M4A/WAV 标签坑、双 IP 填法），七条均在 T420s + Apple TV 真机上验证通过（新视频刷新、切集黑屏关的具体选项未确认，文中已注明）
- 2026-12-28：`faq/sunshine-moonlight-apple-tv.md` — Windows 笔记本投 Apple TV 玩游戏实测问答（Sunshine + Moonlight 配对、localhost 自签证书警告、延迟约 1 秒降码率/降分辨率无效而切电视游戏模式解决、WiFi 发送端参数、网页闪退从托盘 Restart），五条均在真机上验证通过（切中文界面是否成功未确认，文中已注明）；本周仓库无 open issue（state=all 亦为空），无 issue 可回
- 2027-01-01：`xiaomi-debloat/FAQ.md` 新增 Q3 — 澎湃 OS 4.0 上系统应用全卸不掉（包名未变、是 shell 权限被收；国行 4.0.5.0 有卸载成功实测，OS4.0.3.0.XFRIDXM 全灭但 `cmd package suspend` 挂起可行且可逆），均来自真实 GitHub issue 并核实；同时更新 `xiaomi-debloat/README.md` 说明，并新增候选 windows-security-check（待提权版重跑验证）
