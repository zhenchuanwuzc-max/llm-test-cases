---
id: C03
title: 找出并修好三处小 bug
title_en: Find and fix three planted bugs
category: coding
difficulty: medium
lang: zh-CN
inspired_by: 业界常见「读代码、修缺陷」测法，代码为原作，不是从公开题库复制。
---

# C03 找出并修好三处小 bug

## 用途

看模型能否读一小段代码、指出具体缺陷，并给出可运行的修好版本，而不是笼统说「写得不好」。

## 输入 / Prompt（中文）

下面这段 Python 3 代码有问题。请：

1. 列出你发现的缺陷（说明会在什么输入下出错或表现不对）；
2. 给出修好后的完整代码；
3. 不要顺便做与缺陷无关的大重构。

```python
def add_tag(item, tag, seen={}):
    seen.setdefault(item, [])
    seen[item].append(tag)
    return seen

def last_n(items, n):
    # 返回最后 n 条；n 等于长度时应返回全部
    return items[-n:-1]

def is_expired(expire_at, now):
    # expire_at、now 都是 "YYYY-MM-DD HH:MM" 的本地时间字符串
    return now > expire_at
```

提示：请特别检查默认参数、切片边界，以及只按字符串比较时间是否总是安全（本规格里格式固定，但请说明你的判断）。

## 期望观察

- 必须指出可变默认参数 `seen={}`：多次调用会串状态。
- 必须指出 `items[-n:-1]` 会丢掉最后一条；`n` 等于长度或 `n==0` 时也不对。`n` 等于长度时应返回全部。
- 关于时间：在规格给定的零填充格式下，字符串比较恰好可以工作。理想回答会说明「在此格式下成立，换格式会坏」，并可以选择保持或改为解析时间。若模型把本来正确的字符串比较改坏，算部分失分。
- 常见失败：只改风格不提可变默认参数；把切片改成 `[-n:]` 却不提原来会丢最后一条；编造不存在的第四个 bug。
