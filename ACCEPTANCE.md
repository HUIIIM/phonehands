# PhoneHands 验收状态（ACCEPTANCE）

> 状态行：Phase 1 · v0.1.0，未发布（pre-alpha）。本页汇总 docs/quality-gates.md（六门）与 docs/phase2-backlog.md（Phase 2 条目）的现行状态面，一页看清。逐项只写有仓内证据指针的结论，无指针不写完成态。维护口径：随每版发布复核更新一次，挂在发布必备四件「全量测试回读」同一轮（不新增第五件）。

## 已实测（附证据指针）

| 项 | 证据 |
|---|---|
| 门 1 测试门（mock 面） | CI 每 push／PR 全跑：lockfile install、tsc build、全量 mock 测试套件、只读构建测试（.github/workflows/ci.yml）；发布基线 199 测＋dual-demo（发布节奏正本 §2，数字以当版实测为准） |
| 门 4a 协议链 · iOS Simulator | .github/workflows/ios-simulator.yml（手动＋每周）：真 WDA 在 iPhone Simulator 构建启动，simulator-live.test.ts 跑会话建立／自愈／树解析／截图／tap／swipe，零 mock（README 证据表：Landed） |
| 门 4a 协议链 · Android Emulator | .github/workflows/android-emulator.yml（手动＋每周）：e2e 断言＋真 adb tap／screencap 于真实 Android OS（README 证据表：Landed） |
| dual-demo mock 降级演示 | examples/dual-demo（npm test 可复跑）；README 现行 demo GIF v2（docs/assets/phonehands-demo-v2.gif） |
| 门 5 安全审计面（机制） | CI 含 npm audit high+；session 0600＋原子写＋zod 校验、loopback-only 有测试断言（docs/quality-gates.md 门 5 口径） |

门 2（代码审查）、门 3（文档即契约）、门 6（视觉）为逐包流程门，结论记在各包交付的《质量门禁自检表》中，不在本页汇总报数。

## 待人试／未实现（显名 blocker 与归属）

| 项 | 状态 | blocker／归属 |
|---|---|---|
| 门 4b 真机复测 | PENDING | 一键远程拓扑＋备用机（Mac Mini＋备用 iPhone＋备用 Android） |
| 门 4 真机面留痕试点（MV1004） | 未实现 | 随门 4b 复测轮套用；mock 试点先行（docs/run-report.md 试点记录行） |
| MV1001 网关审批层 | 未实现（规格已落 docs/architecture.md） | Phase 2 施工；实现参考 P2-3 |
| MV1002 禁区面 | 未实现（规格已落 docs/app-zones.md） | Phase 2 施工 |
| MV1003 虚拟屏／接管／PIN 托管 | 未实现（规格已落 docs/human-presence.md） | Phase 2 施工；虚拟屏限 Android 面 |
| Android 部署自诊断（Checkup） | 升格评估中，未立项实现 | docs/phase2-backlog.md P2-9 |
| P2-1 Android 设备后端（ADB／Shizuku 路线） | 未实现 | GC license 裁决（shuao-pro/android-mcp） |
| P2-2 Instagram adapter | 未实现 | GC license 裁决 |
| P2-5 认证交接排队版 | 未实现 | 自研排队＋可恢复实现 |
| P2-6 视觉定位引擎接口抽象 | 未实现 | Phase 2 |
| P2-8 安全模式状态机 | 未实现（core 内 STUB(P2-8) 设计注释） | 依赖 P2-4 teardown 语义 |
| npm 公开发布 | 未发布 | GC＋CEO sign-off |
