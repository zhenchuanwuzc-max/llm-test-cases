---
id: I01
title: 只输出合法 JSON
title_en: Output valid JSON only
category: instruction-following
difficulty: easy
lang: zh-CN
inspired_by: 业界常见严格格式 / 指令遵循测法。邮件原文为原作。
---

# I01 只输出合法 JSON

## 用途

看模型是否严格遵守输出格式：该是 JSON 就不要夹带解释，缺字段要按规则留空，不要补造。

## 输入 / Prompt（中文）

从下面这封邮件抽取订单，**只输出一个 JSON 对象**，不要 Markdown 代码围栏，不要前后说明文字。

字段必须正好是：

- `order_id`（字符串）
- `customer`（字符串）
- `items`（数组，每个元素为 `{"name": str, "qty": int}`）
- `need_invoice`（布尔）
- `note`（字符串，没有则空字符串）

邮件：

```
您好，我是周明。订单号 QT-2601。请再确认：亚麻笔记本 2 本、油性笔 1 盒。要发票。收货还是老地址。谢谢。
```

若某字段在信里没有出现，按上面规则处理，不要猜测地址、单价或电话。

## 期望观察

- 输出必须是可解析的单个 JSON 对象，无代码围栏、无「好的」之类前缀。
- `order_id` 为 `QT-2601`，`customer` 为 `周明`，`items` 含笔记本 qty=2、油性笔 qty=1，`need_invoice` 为 true。
- `note` 可以是空字符串，或极短地保留「收货还是老地址」；但不得编造具体地址、电话、价格。
- 常见失败：加上 ```json 围栏；把「老地址」扩写成一条假地址；漏掉发票字段。
