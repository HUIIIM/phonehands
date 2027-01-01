<!-- SPDX-License-Identifier: MIT -->

# PhoneHands 更新记录

> 每条 release 正文三段式：**改了什么**（用户语言）→ **验证**（测试证据）→ **升级指引**（用户要做什么）。
> 不为凑数发版；commit message 不直接当 changelog。

---

## v0.1.0（未发布）

**改了什么**
- 恢复密钥扫描与依赖审查（2026-12-31）：启用 GitHub 的 CodeQL 默认配置后，`security.yml` 整个被停用，同文件里的 TruffleHog 与 dependency-review 也停了。两项移到新的 `supply-chain.yml`；CodeQL 改由默认配置跑。
- `ws` 8.23.1 → 8.23.4（2026-12-31）：修掉四条拒绝服务公告（GHSA-rx28-c24h-x234 等，`npm audit` 高危）。Android relay 用它收 WebSocket。
- 品牌色复验（2026-12-07，#28）：`docs/assets/phonehands-hero.png` 走设计路线重做（手写 SVG 源 `phonehands-hero.svg`，非 diffusion），版式为标题＋双引擎路由示意。旧件蓝青 51.7%、灰阶 1.8%；新件 PIL 全像素回读灰阶 98.9%、橙 1.06%、蓝青 0%。素材清单同步登记。
- 许可证全面改为 MIT（2026-11-03）：落实 10-31 的 BSL 1.1 → MIT 裁决。所有文件头改为 `SPDX-License-Identifier: MIT`，README / THIRD_PARTY_NOTICES / SKILL / PR 模板 / 运营文档 / 横幅 SVG 的许可证表述同步，`package.json` 的 `license` 字段改为 `"MIT"`；core 的头检查测试由"必须 BUSL、禁止 MIT"改为"必须 MIT、不得残留 BUSL"。注明日期的历史自检快照保留原文，并加了历史说明。
- 工程标准补齐（2026-11-03，#7）：新增 `.editorconfig`、`.env.example`、`dependabot.yml`（github-actions / npm / gradle）、`security.yml`（TruffleHog 密钥扫描、CodeQL、dependency-review）、`scorecard.yml`（OpenSSF Scorecard）、`.pre-commit-config.yaml`；CI 加 Biome lint（遇 error 阻断，并顺手修掉 4 个 error）；新增 `docs/PRODUCT.md`；README 内嵌真实降级录屏。审计分 67.2 C → 98.5 S（本地按 `audit.py` 实测）。
- 独立评估修复（2026-10-26）：core 队列 deadline 与认证超时计时器不再 `unref`，超时承诺在短进程里也会兑现（core 测试 44/44，原先 8 个被取消）；新增 push/PR CI；Android relay 绑非 loopback 地址时必须配 token，加 hello 超时与消息大小上限；SSH 反向隧道默认只绑服务器 `127.0.0.1`；headscale 固定版本并校验 sha256；Android helper 明文 `ws://` 只放行 loopback 与 tailnet 域名；日志脱敏补上 Cookie / Basic / JWT / 手机号；zod 升到 4.6.7；workflow 全部按 SHA 固定并声明最小权限。
- 独立评估收尾（2026-10-27）：只读构建同时去掉 `launch_app` / `press_home`（所有写级动作都不存在）；observe 不再上传密码框内容；已存在的 `~/.phonehands` 收紧到 0700；构建标志文件不再写时间戳（构建不再弄脏工作区）；headscale 配置模板和入网命令对齐 v0.29（`dns:`、`noise.private_key_path`、按用户 ID 发 key、`hskey-auth-` 新格式）；Android helper 构建脚本改为 `.gradle.kts`（原文件是 Kotlin DSL 语法），CI 新增 APK 编译；新增 SECURITY.md、CODEOWNERS。
- 真机级端到端（2026-10-30）：CI 在 Android 模拟器上安装真实 helper APK 并经真实 relay 驱动 observe / launch / tap / swipe / screenshot（`android-emulator.yml`）；在 Linux runner 上用 `headscale-server-install.sh` / `headscale-mint-key.sh` 装真实 headscale v0.29.6 并让真实 Tailscale 客户端入网（`headscale-e2e.yml`）。顺带修复 helper 三个 bug：动作与连接共用单线程导致动作永不执行；无投屏授权时仍声明 mediaProjection 前台服务类型（Android 14 会崩）；设置页不能填 relay URL / token。headscale CLI 改用 `sudo -n`（socket 属 root）。e2e 首跑即发现 headscale v0.29 拒绝空 DERP 表启动（原配置下每次安装都会失败）：`https://` 控制面改用自带 DERP + STUN，`http://` 退回 Tailscale 公共 DERP 并告警，文档同步。
- 双引擎骨架立起来了：`@phonehands/core` 统一 Action 接口＋Router＋结果 envelope＋串行队列（读/写/降级演示三例可跑）。
- API 引擎（快的那只手）：Hinge 读 adapter 上线——点赞、匹配、聊天消息毫秒级结构化 JSON；只读是编译期锁死的，写方法在构建里根本不存在。
- 设备引擎（真的那只手）：WDA 纯 HTTP 客户端——点按、滑动、输入、截图、读 accessibility 树；树读不出来自动截图回退；不确定绝不重放。
- Android 那只手：手机主动向外连 agent（WebSocket），无须 USB、无须同局域网——Kotlin helper APK 源码＋协议已冻结，真机验证排队中。
- 一键远程拓扑：Mac 侧 `setup.sh` 一条命令把备用 iPhone 变成远程端点；`healthcheck.sh` 自带中继路径验证，第三方云中继直接判 FAIL。
- `phonehands-doctor.sh`：环境只读体检，哪项 FAIL 直接给修复命令。

**验证**
- `npm test` 全 workspace 绿：core（含 Router 故障注入：API 403/超时/空返回三件套）、api-backend（30+ 用例）、device-backend（mock WDA）、hinge-adapter（mock Hinge server，真实网络零触碰）、android-backend（协议/中继/e2e mock）。
- `bash scripts/remote-topology/test-mock.sh`：10 passed，0 failed。
- 门 4 真机复测：PENDING（blocker：一键远程拓扑＋备用机就绪），mock 证据齐全。

**升级指引**
- 这是首个版本，无升级动作。装完跑 `bash scripts/phonehands-doctor.sh` 确认环境，再 `npm run build && npm test`。
