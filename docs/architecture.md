<!-- SPDX-License-Identifier: MIT -->

# PhoneHands 架构

## 双引擎总览

```mermaid
graph TB
    Agent[Agent / Skill] --> Core["@phonehands/core<br/>统一 Action 接口"]
    Core --> Router{Router}
    Router -->|读 · 毫秒级| APIE["@phonehands/api-backend<br/>逆向 HTTP 客户端"]
    Router -->|写 · 像真人| DEVEi["@phonehands/device-backend<br/>WDA 纯 HTTP 客户端"]
    Router -->|写 · 无线优先| DEVEa["@phonehands/android-backend<br/>WebSocket，手机主动拨出"]
    APIE --> Adapters["adapters/*<br/>每 App 一个 adapter（首个：hinge，只读）"]
    DEVEi --> WDA["iPhone 上的 WebDriverAgent<br/>Mac 侧一键远程拓扑接入"]
    DEVEa --> Helper["Android helper APK<br/>AccessibilityService + MediaProjection"]
```

## Router 决策（一句话）

读走 API（快），写走设备（真）。API 连续失败（403/429/超时三件套，故障注入测试覆盖）→ 标 `degraded` → 设备引擎接管。

## 结果 envelope（统一契约）

```ts
{ ok: boolean, backend: "api" | "device", latency_ms: number, degraded: boolean, evidence: object }
```

- `backend`：这一下是哪只手动的——永远以它为准，不猜。
- `degraded:true`：降级发生，调用方必须知道。
- `evidence.uncertain=true`：写操作超时/断连，不确定执行了没——**绝不重放**（the no-auto-replay rule），Router 或人决定下一步。

## 动作表（core 定义）

`observe / tap / tap_text / swipe / type_text / read / launch_app / press_home / screenshot`

每个引擎用 `capabilities.ts` 向 Router 声明自己会什么、不会什么。API 引擎在 Phase 1 是**编译期只读**：写方法在代码层面不存在，不是运行时开关。

## 设备引擎降级链（iOS，caller flow）

1. `observe()` 树优先：可用返回 `ok:true, degraded:false`。
2. 树不可用 → 截图，`ok:true, degraded:true, evidence.tree_unavailable=true`。单次尝试，不盲重试。
3. 调用方（Router/模型视觉/人）给**归一化框**（0..1）。
4. `screenshotToTapPoint(shot, box, { logicalWidth, logicalHeight, screenshotOrientation })` → WDA 坐标；方向不一致 loud fail。
5. `tap(x, y)` 单次；超时/断连 → `ok:false, evidence.uncertain=true`，不重放。

## Android 无线链路

手机主动向外拨 WebSocket（`PHONEHANDS_RELAY_URL` 约定），无须 USB、无须同局域网、无须 root。
协议见 `packages/android-helper/PROTOCOL.md`（已冻结）；真机验证排队中（门 4 PENDING）。

## 网关审批层（MV1001／MV424 架构级升级）

**拦截点位置。** 审批判定发生在网关层：Router 已决定动作与引擎、调用尚未下发到设备/API 引擎之前，网关按动作分类查审批策略，命中即挂起。agent 的指令面（prompt、工具参数里的自述理由、上下文中的「已授权」声明）不进入判定，改口、说服、重复请求都不改变挂起结果——绕过路径在结构上不存在。本节为审批层的规格正本；phase2-backlog P2-3（agent-gate 模式，`approval_required` 拦截）为实现参考模式，其 -32010 错误语义可沿用。

**挂起对象结构。** 每次挂起生成一条 SuspensionRecord，字段定义如下（TypeScript 形态，与 core 结果 envelope 同风格）：

```ts
interface SuspensionRecord {
  suspension_id: string;        // 本次挂起唯一 ID
  kind: "approval" | "auth";    // 挂起因：风险动作审批 | 认证交接（见下节分工）
  session_id: string;           // 发起调用的会话
  device_id: string;            // 目标设备
  lease_id: string;             // 当前会话租约；批准不跨租约复用
  tool_name: string;            // core Action 名（tap / type_text / launch_app …）
  action_class: string;         // 动作分类（见默认挂起集的分类表）
  target_app: string | null;    // 目标 App 包名 / bundle id，无则 null
  params_digest: string;        // 调用参数规范化后的 SHA-256 摘要
  params_redacted: object;      // 脱敏参数快照，仅供审批人判读
  risk_tier: "A" | "B" | "C";   // 挂起档位（见默认挂起集）
  created_at: string;           // ISO 8601
  expires_at: string;           // approval 类 = created_at + 60s；auth 类见下节
  state: "pending" | "approved" | "rejected" | "expired" | "consumed";
  decided_by: string | null;    // 审批人标识（本地用户 / 预授权规则 ID）
  decision_channel: string | null; // 决定到达的通道（本地确认面 / 预授权）
  resume_token: string | null;  // 一次性恢复令牌，只存摘要、永不落日志明文
}
```

**参数绑定。** 批准只对 `params_digest` 与被批准记录完全一致的调用有效：工具名、目标 App、参数任一字段变化，原批准即失效，调用重新挂起。`resume_token` 一次性，消费后记录转 `consumed`，不得重放；批准不跨会话、不跨设备、不跨租约转移。此条与写操作「不确定即不重放」（MV427）同向：审批面同样不给第二次免费执行。

**默认挂起集。** 按动作分类分三档，出厂默认如下；分类在各引擎的 `capabilities.ts` 声明，未分类动作按 B 档处理（默认从严）：

| 档 | 动作类 | 出厂默认 | 可否调 |
|---|---|---|---|
| A | 付款、交易、转账（一切资金流出动作） | 挂起，逐次人批 | 不可由 agent 或任务级配置关闭；仅用户在网关策略面逐类改档 |
| B | 发送（消息/邮件/帖子）、下单提交、删除、拨打电话、安装/卸载 App、打开外链（跳出当前 App 的 http(s) 跳转）、修改系统或 App 设置 | 挂起，逐次人批 | 用户可在网关策略面逐项放行；放行记录入审计 |
| C | 其余全部动作（每步模式） | 默认放行 | 用户开启「每步确认」后全量挂起 |

**超时与默认拒绝。** approval 类挂起 60 秒无人决定 → `state=expired`，按拒绝处理：调用返回 `ok:false, evidence.approval_expired=true`，不下发引擎。过期不自动重试、不排队续命；agent 须重新发起调用并重新挂起。60 秒的口径是「宁可误拦、不可误放」：高风险动作错过窗口的代价是重发一次，误放的代价不可逆。

**与认证交接（pause/resume）的关系。** 两者共用同一网关拦截点、同一 SuspensionRecord 结构，以 `kind` 区分，是两种挂起因：

- `kind="auth"`：凭据类场景（密码/验证码/指纹屏）。沿用现行认证交接——pause → 人在设备上亲自完成 → resume；框架永不碰密码/OTP 的铁律不变。此类不设 60 秒超时（人完成认证的时间不可预算），以会话租约到期为界，租约到期未完成按放弃处理。
- `kind="approval"`：风险动作类。人作的是批准/拒绝决定，不在设备上输入任何凭据；审批人看到的只有 `params_redacted` 脱敏快照与动作分类。适用 60 秒默认拒绝。

同一调用先后命中两类时串行处理：先 approval 后 auth，各自独立记状态、独立计时（approval 的 60 秒在 auth 挂起期间暂停计还是继续计——定版：继续计，过期则整次调用按拒绝收尾，auth 挂起随之作废，避免「先骗认证、再等批准过期重来」的组合面）。

**审计。** 每次挂起、决定、过期、消费写 append-only 审计条目（承 P2-7 口径）：`resume_token` 与任何凭据永不进 agent 上下文、永不落日志明文，只记 present/absent 与摘要；审计条目含 suspension_id、动作分类、档位、决定与耗时，供 MV1004 留痕报告引用。

## 安全模型（摘要）

- 只读编译期开关；写默认拒绝 allowlist（Phase 2 预留）。
- 认证交接：pause → 人在手机上完成 → resume；框架永不碰密码/OTP。
- loopback-only 设备链路；审计日志全链路脱敏；一键断连。
- 完整版 Phase 3 出 `docs/security.md`。

## Adapter 开发指南（给贡献者）

1. 在 `adapters/<app>/` 建包，scope `@phonehands/<app>-adapter`。
2. 读操作走 `@phonehands/api-backend` 的模块（fingerprint/http-client/login-state-machine/session-store/redact）；写操作 Phase 1 不做。
3. 构造函数**必须**要求显式 `baseUrl`，不许有生产默认（测试红线：mock server 只跑 127.0.0.1）。
4. 每个结果包 core envelope；`capabilities.ts` 声明能力表。
5. 测试：mock server＋故障注入（403/429/412）；secret 进日志路径喂假值断言零残留。
6. `THIRD_PARTY_NOTICES.md` 登记任何新上游；新文件加 `SPDX-License-Identifier: MIT` 头。
7. PR 模板走 `.github/pull_request_template.md`；文档即契约——README 里的每个能力都要有测试对应。
