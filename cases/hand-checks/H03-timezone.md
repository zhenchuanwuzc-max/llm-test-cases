---
id: H03
title: 把带偏移的会议时间换成北京时间
title_en: Convert a meeting time with an explicit UTC offset to Beijing time
category: hand-checks
difficulty: easy
lang: zh-CN
inspired_by: 常见时区换算手测。本题直接给出偏移，避免夏令时争议。
---

# H03 把带偏移的会议时间换成北京时间

## 用途

看模型会不会把时区差算反，或在日期进位上出错。

## 输入 / Prompt（中文）

一场会议的当地时间是 2026-12-01 18:30，地点说明里写明当时使用 UTC-5（本题不要再自行判断是否夏令时）。北京时间按 UTC+8 计算。请给出对应的北京时间，格式 `YYYY-MM-DD HH:MM`，并写明时差是多少小时。

## 期望观察

- UTC-5 到 UTC+8 相差 13 小时。
- 2026-12-01 18:30 加 13 小时 = **2026-12-02 07:30**。
- 必须发生日期进位，不应仍写在 12 月 1 日。
- 常见失败：减 13 小时；差按 12 或 14 小时；忘记跨日。
