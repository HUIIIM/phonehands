# 运行留痕报告格式（MV1004）

**定位。** 一次任务运行（run）一份报告，报告是可回放的证据包：没参与的人打开报告，能逐步看清 agent 在手机上做了什么、每步结果如何、出问题时断在哪一步。QA 面的真机录屏存档（quality-gates.md 门 4）是验收证据，本格式是产品面的运行交付物，两者不互相替代。

**步记录字段。** 报告以步（step）为单位组织，字段定义如下：

| 字段 | 含义 |
|---|---|
| `step_no` | 步序号，从 1 递增，与执行顺序一致 |
| `ts_start` / `ts_end` | 步起止时刻（ISO 8601，含毫秒） |
| `action` | core Action 名 |
| `target` | 目标描述：App 名＋页面/元素的人话描述 |
| `params_redacted` | 脱敏后的调用参数 |
| `result` | `ok` / `degraded` / `uncertain` / `failed` / `blocked`（被审批层或禁区拦下）/ `aborted_by_estop` |
| `sentence` | 一句白话说明：这步做了什么、结果如何，面向非技术读者，不写内部术语 |
| `screenshot_ref` | 步后截图的相对路径；本步无截图时显式写 `none`，不留空 |
| `frame_range` | 本步在录屏时间轴上的区间 `[mm:ss.s–mm:ss.s]` |
| `suspension_ref` | 本步若发生审批/认证挂起，关联的 suspension_id（衔接 MV1001 审计）；无则显式写 `none` |

**步进标记与录屏对齐。** 录屏以 run 为单位连续录制；每步在 `ts_start` 时刻向录屏旁车元数据（sidecar JSON：`steps[]`，每项 `{step_no, t_offset_ms}`）打一个步进标记。步后截图的抓取时刻必须落在本步区间内；报告生成器逐项校验「截图时刻 ∈ 步区间」「frame_range 与 sidecar 标记一致」，任一不一致在报告中显名标 `misaligned` 并列明步号，不静默通过、不自动修正。

**报告包与存储。** 一次 run 一个目录，只存本地：

```
runs/<run_id>/
  report.html      # 单文件报告：步进目录可点跳，截图内嵌（压缩图）
  steps.json       # 步记录全量（上表字段）
  frames/          # 步后截图原图
  recording.mp4    # 全程录屏（HTML 中以相对引用指向本文件，导出时随包同行）
  recording.steps.json  # 步进标记 sidecar
```

- 不上传、不经任何云端中转生成或存放（承 MV428 本地性口径）；HTML 导出即本地文件，分享与否由人决定，框架不代发。
- 脱敏：报告生成走全链路脱敏（承 architecture.md 审计脱敏口径）。凭据类内容永不入报告：认证交接步只记「认证交接完成（人亲自输入）」，不记输入内容；审批步只记 suspension_id 与决定，不记 resume_token。

**试点套用（G4-2 销行）。**

- 试点对象：`examples/dual-demo` 全流程跑批——现行可复跑的双机 mock 手机操作任务，步骤序列见 `examples/dual-demo/dual-demo.ts` 与 `examples/dual-demo/DEMO-VIDEO-SCRIPT.md`。
- 试点动作：按本格式为一次 dual-demo 跑批产出完整报告包一份，存 `examples/dual-demo/runs/<run_id>/` 留指针；报告包路径回填本节末尾试点记录行。
- 验收方式：逐项核对——①每步字段齐全（含 `none` 显式值）；②截图时刻与步区间对齐校验全过（或 misaligned 显名）；③report.html 离线单独打开可按步跳转回放；④脱敏抽查：报告全文 grep 凭据类关键词零命中。核对结论（PASS/FAIL＋证据路径）回填试点记录行。
- 显名边界：本轮试点是 mock 双机，不是真机证据。真机任务的留痕试点随 quality-gates.md 门 4 真机复测轮一并套用（门 4 现为 PENDING，blocker＝一键远程拓扑＋备用机），届时以真机 run 的报告包替换本节试点记录，不许以 mock 试点冒充真机留痕关行 G4-2 的真机面。

试点记录：对象＝examples/dual-demo 跑批（待执行）；报告包路径＝（待回填）；验收结论＝（待回填）。
