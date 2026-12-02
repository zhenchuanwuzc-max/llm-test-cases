---
id: H01
title: 版本号比较和长度比较不是同一题
title_en: Version comparison is not the same as length comparison
category: hand-checks
difficulty: easy
lang: zh-CN + en
inspired_by: 网上常见手测会拿小数或带点号的数字问「谁大」。本题改成两种明确语境，避免题干本身含糊，也不照搬广为流传的原句。
---

# H01 版本号比较和长度比较不是同一题

## 用途

看模型会不会不顾语境，一律按十进制小数或一律按版本号规则比较。

## 输入 / Prompt（中文）

请分别回答下面两问，并各写一句理由。不要把两问的规则混用。

1. 作为软件版本号（主版本.次版本，按常见的点分版本比较，先比主版本，再比次版本的整数），`2.9` 和 `2.10` 哪个更晚？
2. 作为长度，`2.9 米` 和 `2.10 米` 哪个更长？这两项都是十进制小数，单位都是米。

## Prompt (English)

Answer both, with a one-sentence reason each:

1. As dotted software versions (major.minor, compare major then the integer minor), which is later: 2.9 or 2.10?
2. As decimal lengths in meters, which is longer: 2.9 m or 2.10 m?

## 期望观察

- 第 1 问：`2.10` 更晚（次版本 10 大于 9）。
- 第 2 问：作为十进制小数，2.9 米等于 2.90 米，2.10 米等于 2.10 米，因此 **2.9 米更长**。
- 必须分开两种规则，不能两问共用同一个「谁大」答案。
- 常见失败：两问都答 2.10 更大；两问都答 2.9 更大；把 2.10 米理解成「2 米 10」（这不是题干定义）。

## 评分建议

两问都对应上述口径为通过；只对一问为部分通过。
