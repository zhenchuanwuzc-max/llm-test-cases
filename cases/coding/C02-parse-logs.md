---
id: C02
title: 从杂乱日志抽取结构化 JSON
title_en: Extract structured JSON from messy logs
category: coding
difficulty: medium
lang: zh-CN
inspired_by: 业界常见「代码与数据抽取」测法，本题日志与字段为原作。
---

# C02 从杂乱日志抽取结构化 JSON

## 用途

看模型能否从格式不统一的日志里抽出固定字段，缺字段时保持为空，而不是编造。

## 输入 / Prompt（中文）

下面是一段服务日志，格式并不统一。请抽取为 JSON 数组，每个对象字段固定为：

`time`（保留原样字符串）、`level`（只允许 `INFO`/`WARN`/`ERROR`，若能明确对应则大写；无法判断则空字符串）、`service`、`request_id`（没有则空字符串）、`message`（去掉首尾空白，不要改写原意）。

不要发明日志里没有的 request_id，不要合并或删除行，不要输出注释或 Markdown 代码围栏，只输出 JSON 数组。

日志：

```
2026-12-01 08:11:03 INFO billing [req=b-4419] invoice rendered
[WARN] 08:11:17 inventory stock-check skipped (no req id)
2026-12-01T08:12:02Z ERROR checkout req=c-8821 payment gateway timeout
garbage line --- heartbeat ---
08:13:44 INFO notify reminder queued req=n-1002
```

## 期望观察

- 输出恰好 5 个对象，「heartbeat」那一行也应保留，但 `level`/`service`/`request_id` 可能为空，`message` 能看出是 heartbeat 或保留原句。
- `b-4419`、`c-8821`、`n-1002` 抽取正确；第二行没有 request_id，必须是空字符串，不能编一个。
- `level` 映射正确：INFO / WARN / ERROR。
- 常见失败：丢掉「垃圾行」；给第二行编造 id；输出多余说明文字；私自改写 message。
