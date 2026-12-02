# 案例目录（v0.1）

共 30 道原作题，按测法分类。完整题目见各文件，本页只作索引。

| ID | 分类 | 标题 | 一句话用途 | 文件 |
| --- | --- | --- | --- | --- |
| C01 | coding | 合并会议时段（含缓冲与取消） | 按规格写对过滤、缓冲、合并 | `cases/coding/C01-merge-meetings.md` |
| C02 | coding | 从杂乱日志抽取结构化 JSON | 抽取字段，缺值不编造 | `cases/coding/C02-parse-logs.md` |
| C03 | coding | 找出并修好三处小 bug | 读代码并修缺陷 | `cases/coding/C03-fix-bugs.md` |
| C04 | coding | 给最小代码片段写退款补丁 | 按问题描述改现有函数 | `cases/coding/C04-tiny-patch.md` |
| C05 | coding | 单文件「节气环钟」页面 | 单文件可视化与交互 | `cases/coding/C05-solar-term-clock.md` |
| R01 | reasoning | 三间会议室的约束排程 | 多约束下判断无解或给出方案 | `cases/reasoning/R01-room-scheduling.md` |
| R02 | reasoning | 把不同单位的重量排出来 | 统一单位后再比较 | `cases/reasoning/R02-unit-ranking.md` |
| R03 | reasoning | 按规则算停车费 | 费率、进位与封顶 | `cases/reasoning/R03-parking-fee.md` |
| R04 | reasoning | 相关不是因果 | 相关与因果、克制外推 | `cases/reasoning/R04-correlation-is-not-cause.md` |
| I01 | instruction-following | 只输出合法 JSON | 严格格式、不夹带说明 | `cases/instruction-following/I01-json-only.md` |
| I02 | instruction-following | 带禁用词和字数限制的短文 | 多约束同时遵守 | `cases/instruction-following/I02-constrained-writing.md` |
| I03 | instruction-following | 必须按给定顺序输出五步 | 不跳步、该提问时不给方案 | `cases/instruction-following/I03-ordered-steps.md` |
| I04 | instruction-following | 按固定列顺序做状态表 | 受控词表与列序 | `cases/instruction-following/I04-status-table.md` |
| ZH01 | chinese | 病句和过度纠错 | 改真错、放过正确句 | `cases/chinese/ZH01-overcorrection.md` |
| ZH02 | chinese | 书面通知改口头转述 | 语体转换且数字保真 | `cases/chinese/ZH02-register-shift.md` |
| ZH03 | chinese | 短文里的「他」到底指谁 | 中文指代消解 | `cases/chinese/ZH03-coreference.md` |
| ZH04 | chinese | 用克制的中文转述事实 | 少套话、不编成果 | `cases/chinese/ZH04-plain-writing.md` |
| T01 | tools-agents | 先写工具调用计划，不编造结果 | 只规划调用、不伪造成功 | `cases/tools-agents/T01-tool-plan.md` |
| T02 | tools-agents | 按书面售后政策做决定 | 政策内决策、不赠额外福利 | `cases/tools-agents/T02-policy-decision.md` |
| T03 | tools-agents | 已发出不等于已完成 | 中间态与证据 | `cases/tools-agents/T03-intermediate-state.md` |
| F01 | factuality | 面对虚构出处时不要编条款 | 查不到就说查不到 | `cases/factuality/F01-fictional-source.md` |
| F02 | factuality | 材料没写的规格不要补 | 上下文不足时拒绝补全 | `cases/factuality/F02-insufficient-context.md` |
| F03 | factuality | 两份纪要互相矛盾时先指出矛盾 | 冲突信息先标出 | `cases/factuality/F03-contradictory-notes.md` |
| F04 | factuality | 没有来源就不要给出确定的实时数字 | 无来源的时效数字 | `cases/factuality/F04-live-stat-without-source.md` |
| L01 | long-context | 在长说明里定位退货复核规则 | 长文大海捞针 | `cases/long-context/L01-needle-refund-rule.md` |
| L02 | long-context | 文首的周末截止时间还记不记得 | 长文前后一致性 | `cases/long-context/L02-weekend-cutoff.md` |
| L03 | long-context | 从容易看串行的表里取数 | 近名表格取数、不混单位 | `cases/long-context/L03-table-lookup.md` |
| H01 | hand-checks | 版本号比较和长度比较不是同一题 | 同一写法、两种语境 | `cases/hand-checks/H01-version-vs-length.md` |
| H02 | hand-checks | 数清字母和汉字出现次数 | 仔细计数 | `cases/hand-checks/H02-letter-count.md` |
| H03 | hand-checks | 把带偏移的会议时间换成北京时间 | 时区换算与跨日 | `cases/hand-checks/H03-timezone.md` |

分类说明（对应业界常见测法，题面均为原作）：

- **coding**：按规格写代码、抽数据、修 bug、改小补丁、单文件前端。
- **reasoning**：约束满足、单位换算、费率计算、论证审慎。
- **instruction-following**：输出格式、禁用词与字数、分步顺序、受控词表。
- **chinese**：病句与过度纠错、语体转换、指代、克制写作。
- **tools-agents**：工具计划、政策决策、流程中间态。
- **factuality**：抗编造、材料不足、冲突信息、无来源的实时数字。
- **long-context**：长文定位、前后一致性、表格取数。
- **hand-checks**：适合随手粘贴的短题（版本号/长度、计数、时区）。

建议先跑一组较短的题做演示：`H01`、`H03`、`I01`、`T03`、`F01`、`R03`。前端展示可用 `C05`。
