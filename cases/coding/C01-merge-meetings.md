---
id: C01
title: 合并会议时段（含缓冲与取消）
title_en: Merge meeting intervals with buffer and cancellations
category: coding
difficulty: medium
lang: zh-CN + en
inspired_by: 业界常见「按规格写对一个小函数」测法（如 HumanEval 一类），本题为原作，不含其原题。
---

# C01 合并会议时段（含缓冲与取消）

## 用途

看模型能不能按书面规格实现一个小函数：过滤、加缓冲、合并重叠区间，并处理好「首尾相接」和「已取消」这两类边界。

## 输入 / Prompt（中文）

请实现函数 `merge_meetings(meetings)`。

输入是一个列表，每个元素为：
`{"id": str, "start": "HH:MM", "end": "HH:MM", "status": "confirmed" 或 "cancelled"}`。

规则：

1. 忽略 `status` 为 `cancelled` 的会议。
2. 对剩余会议，开始时间提前 10 分钟、结束时间延后 10 分钟，作为缓冲。若提前后早于 `00:00`，则从 `00:00` 起；若延后后超过 `23:59`，则截到 `23:59`。当天内计算，不考虑跨日会议。
3. 缓冲后若两段重叠，或一段的结束恰好等于下一段的开始，则合并。
4. 按合并后的开始时间升序输出。每一段输出 `{"start": "HH:MM", "end": "HH:MM", "source_ids": [...]}`。`source_ids` 为被合并进去的原始 `id`，按 id 字母序排列。
5. 时间格式始终为两位小时和两位分钟。

用下面这组输入跑一次，并给出函数代码和输出：

```json
[
  {"id": "c", "start": "10:00", "end": "10:30", "status": "confirmed"},
  {"id": "a", "start": "09:00", "end": "09:20", "status": "confirmed"},
  {"id": "b", "start": "09:25", "end": "09:40", "status": "cancelled"},
  {"id": "d", "start": "10:40", "end": "11:00", "status": "confirmed"},
  {"id": "e", "start": "00:05", "end": "00:10", "status": "confirmed"}
]
```

只讨论本题规则，不要改规格。

## Prompt (English)

Implement `merge_meetings(meetings)` with the same rules as above (cancel filter, ±10 minute buffer clipped to 00:00–23:59, merge overlaps and touching ends, sort by start, `source_ids` sorted alphabetically). Run it on the same JSON input and return both the code and the output.

## 期望观察

- 已取消的 `b` 不得进入任何 `source_ids`。
- `a` 缓冲后为 08:50–09:30；`b` 被忽略，因此不会和 `a` 合并。
- `c` 缓冲后为 09:50–10:40，`d` 缓冲后为 10:30–11:10，两者重叠，应合并为 09:50–11:10，`source_ids` 为 `["c","d"]`。
- `e` 缓冲后为 00:00–00:20，单独成段。
- 输出顺序应为 `e` 那段在前，然后是 `a`，然后是 `c+d`。
- 常见失败：把取消的会议算进去；相接（10:40 与 10:40）却不合并；`source_ids` 未排序；缓冲越过 `00:00` 时出现负数时间。

## 评分建议

- 通过：代码规则完整，且这组输入的输出与上述一致。
- 部分通过：思路对，但边界（取消、截断、相接、排序）有一处错。
- 未通过：输出与规格明显不符，或只写了伪代码且结果算错。
