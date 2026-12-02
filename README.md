# LLM Test Cases

一套用于测试大模型的**公开原作案例**。

作者：吴振川（GitHub：[zhenchuanwuzc-max](https://github.com/zhenchuanwuzc-max)）  
仓库地址：https://github.com/zhenchuanwuzc-max/llm-test-cases  
许可：[CC BY 4.0](LICENSE)

本仓库不是某个官方榜单的镜像，也不提供可拿去对标 MMLU、SWE-bench、C-Eval 的分数。它把业界常用的测法改写成可以公开引用、可以手工复现的新题，方便在聊天窗口或测评脚本里直接使用。

## 这里有什么

v0.1 共 30 道题，按测法分成 8 类。目录见 [cases/catalog.md](cases/catalog.md)。

| 分类 | 编号 | 测什么 |
| --- | --- | --- |
| 编码 `coding` | C01–C05 | 按规格写函数、抽日志、修 bug、改小补丁、单文件可视化页面 |
| 推理 `reasoning` | R01–R04 | 约束排程、单位换算、费率计算、相关与因果 |
| 指令遵循 `instruction-following` | I01–I04 | 只输出 JSON、字数与禁用词、分步顺序、受控状态表 |
| 中文 `chinese` | ZH01–ZH04 | 病句与过度纠错、语体转换、指代、克制转述 |
| 工具与代理 `tools-agents` | T01–T03 | 工具调用计划、书面政策决策、已发出不等于已完成 |
| 事实与幻觉 `factuality` | F01–F04 | 虚构出处、材料不足、冲突纪要、没有来源的实时数字 |
| 长上下文 `long-context` | L01–L03 | 中等长文定位规则、文首时间仍否记得、近名表格取数 |
| 短手测 `hand-checks` | H01–H03 | 版本号与长度不是同一题、计数、时区换算 |

每道题通常包含：标题、用途、提示词（必要时中英都有）、期望观察、评分建议（通过 / 部分通过 / 未通过）。

## 怎么用

1. 打开 `cases/catalog.md` 选一道题，或先用较短的一组做演示：`H01`、`H03`、`I01`、`T03`、`F01`、`R03`。需要可视化展示时用 `C05`。
2. 把题目里的「输入 / Prompt」原样发给模型。不要先把「期望观察」贴给它。
3. 记录日期（北京时间）、模型名称与档位、参数，对照「期望观察」判断通过、部分通过或未通过。
4. 需要留底时，复制 `results/TEMPLATE.md`。

同一道题比较不同模型时，应使用同一份提示词和尽量相同的参数。

## 这不是什么

- 不是 MMLU、HumanEval、C-Eval、SWE-bench 等评测集的题目合集。
- 不是自动打分的完整框架。v0.1 以手工评测为主，不附带必须运行的评测脚本。
- 长上下文三题是「可粘贴的中等长文」，用来检查有没有读到关键规则，不是十万级 token 压测。
- 单次手测结果不能写成某张公开排行榜的成绩。

业界常见测法的官方出处见 [SOURCES.md](SOURCES.md)，或题目开头的 `inspired_by` 字段。那些链接只说明「这类测法常见」，不是拷贝源。

## 许可与引用

原作内容采用 CC BY 4.0。公开发帖或转载请署名，并给出本仓库链接。详见 [LICENSE](LICENSE)、[NOTICE.md](NOTICE.md)、[CITATION.md](CITATION.md)。
