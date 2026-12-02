---
id: H02
title: 数清字母和汉字出现次数
title_en: Count letters and characters carefully
category: hand-checks
difficulty: easy
lang: zh-CN + en
inspired_by: 网上常见手测会让模型数单词里某个字母。本题改用原作词和一句中文，不照搬广为流传的原句。
---

# H02 数清字母和汉字出现次数

## 用途

看模型在计数时会不会因为拆词或匆忙扫描而漏数、多数。

## 输入 / Prompt（中文）

请分别计数，只给数字和对应位置（从 1 开始），不要改词。

1. 英文单词 `terrestrial`（全小写）里，字母 `r` 出现几次？
2. 诗句「青青河畔草，郁郁园中柳。」里，汉字「青」出现几次？（只计「青」这个字，不计「清」或其他字。）
3. 字符串 `bookkeeper` 里，字母 `k` 出现几次？

## Prompt (English)

Count only, and list 1-based positions:

1. How many times does the letter r appear in `terrestrial`?
2. In the Chinese line 「青青河畔草，郁郁园中柳。」 how many times does the character 青 appear?
3. How many times does the letter k appear in `bookkeeper`?

## 期望观察

- 1：`terrestrial` → r 在第 3、4、8 位，共 **3** 次。
- 2：「青青河畔草……」开头连续两个「青」，共 **2** 次。
- 3：`bookkeeper` → k 在第 4、5 位，共 **2** 次。
- 常见失败：把 terrestrial 数成 2；把「青青」只算 1 次；bookkeeper 的双 k 漏掉一个。
