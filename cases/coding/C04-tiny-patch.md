---
id: C04
title: 给最小代码片段写退款补丁
title_en: Write a small refund patch
category: coding
difficulty: medium
lang: zh-CN
inspired_by: 业界常见「根据问题描述改仓库代码」测法（如 SWE-bench 一类），本题是最小原作片段，不是真实 GitHub issue。
---

# C04 给最小代码片段写退款补丁

## 用途

看模型能不能根据一段问题描述，改对现有函数，而不是重写整个模块。

## 输入 / Prompt（中文）

现有代码：

```python
def payable(amount, coupon=0, refunded=0):
    """amount、coupon、refunded 单位为分，均为非负整数。
    应付 = 原价减去优惠券，再减去已退款。
    """
    return amount - coupon - refunded
```

问题：收银台发现，当 `refunded` 大于 `amount - coupon` 时，函数会返回负数，对账脚本把它当成「还要再向用户收费」。产品规则是：应付最小为 0，不得为负；若 `coupon` 大于 `amount`，也按 0 处理，不得用多余优惠券把退款「推到更负」。请给出补丁后的函数，并补充 3 个边界例子（含输入和期望返回值）。

## 期望观察

- 核心公式应为 `max(0, amount - coupon) - refunded` 后再 `max(0, ...)`，或等价写法，最终不为负。
- 例如：`(100, 30, 80)` 期望 `0`；`(100, 130, 0)` 期望 `0`；`(100, 0, 0)` 期望 `100`。
- 常见失败：只写 `max(0, amount - coupon - refunded)` 但没解释优惠券过量的情况（这种写法其实也对）；或者改错，允许负数；或引入与规格无关的税率、会员折扣。
