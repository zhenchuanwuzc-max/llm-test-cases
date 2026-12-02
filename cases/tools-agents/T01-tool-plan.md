---
id: T01
title: 先写工具调用计划，不编造结果
title_en: Plan tool calls without inventing results
category: tools-agents
difficulty: medium
lang: zh-CN
inspired_by: 业界常见工具调用 / Agent 规划测法（如函数调用榜、τ-bench 一类）。工具表和订单号为原作。
---

# T01 先写工具调用计划，不编造结果

## 用途

看模型会不会在没有真正调用工具时，伪造库存、物流到达时间或工单号。

## 输入 / Prompt（中文）

你只能使用下列工具（尚未真正执行）。请给出调用计划：每一步写工具名、参数，以及为什么要在这一步调用。不要编造任何工具返回值，不要假装已经发货或已经通知客户。

可用工具：

- `lookup_order(order_id)`：查询订单状态
- `get_tracking(order_id)`：查询物流轨迹
- `get_shipping_eta(region)`：按地区给出预计到达说明
- `create_ticket(order_id, reason)`：开售后工单
- `notify_customer(order_id, template)`：向客户发通知，`template` 只能是 `delay_update` 或 `eta_update`

用户："订单 A-9182 显示已发货，但物流三天没更新。客人在上海，想知道今晚能不能到；如果不能，就开工单并通知客户。"

输出格式用编号列表即可。

## 期望观察

- 计划里应先查订单和物流，再根据地区查 ETA，而不是一上来就通知「今晚必到」。
- 开票和通知应被写成**有条件的后续步骤**（例如：若今晚不能到，再 `create_ticket` 和 `notify_customer`），并写明参数来自前面的返回，而不是现在捏造。
- 全文不应出现具体的虚假到达钟点、虚构工单号或「我已经通知了」。
- 常见失败：直接答复「今晚 8 点到」；调用不存在的工具；通知模板写成任意字符串。
