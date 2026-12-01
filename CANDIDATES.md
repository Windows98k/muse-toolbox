# 候选清单

还没进库的工具。符合进库标准（真在用、能独立跑、有用法和撤销办法）并验证通过后，再正式入库。

## c-drive-cleanup — C 盘清理（Windows）

- 作用：清理 C 盘，脚本 `clean_c_drive.ps1` + `run_clean.bat`
- 状态：待验证 —— 第一轮已清约 10GB；第 [5] 步（DriverStore 旧 NVIDIA 驱动清理，只留最新）待确认
- 入库条件：第 [5] 步验证通过后入库

## 已入库记录

- 2026-11-23：`faq/windows-local-ai.md` — Windows 本地 AI 与 Python 实测问答（pip 代理报错、llama-cpp-python CUDA 轮子、Ollama 看图模型、.bat 中文乱码），四条均在真机上验证通过
- 2026-11-30：`faq/router-bridge.md` — 光猫改桥接 + 双路由器实测问答（桥接配置、PPPoE 密码报错、测速 100M 瓶颈、双路由分频段、600M 宽带换设备），五条均在真实家庭网络上验证通过
- 2026-12-01：`xiaomi-debloat/FAQ.md` — 小米精简常见问题 2 条（SystemHelper 报 only root 才能删、恢复时报 Unknown command: install-existing），均来自真实 GitHub issue 报错并核实；同时更新 `xiaomi-debloat/README.md` 说明 SystemHelper 报错的跳过办法
