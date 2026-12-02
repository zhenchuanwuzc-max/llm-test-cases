# 业界常见测法出处（已核链接，不是拷贝源）

核链方式：对本页列出的地址用 `curl -L` 访问公开页面，记录最终 URL 与 HTTP 状态。核链时间约 **2026-12-02 08:10–08:12 北京时间**。本轮 GitHub API 返回 403（rate limit exceeded），因此**不在这里写星数、fork 数或最近一次 push 的精确时间**；这些数字待有 API 或页面侧栏快照时再补。

下面的仓库和页面只用来说明「这类测法在业界常见」。本套案例是原作，没有整篇搬这些评测集的题目。

## 综合评测框架（覆盖多种能力）

| 名称 | 常见测什么 | 已核地址 | 本轮状态 | 协议（若已看到） |
| --- | --- | --- | --- | --- |
| EleutherAI lm-evaluation-harness | 统一跑大量学术基准 | https://github.com/EleutherAI/lm-evaluation-harness | HTTP 200 | `LICENSE.md` 可见 MIT（Copyright 2020 EleutherAI） |
| OpenCompass | 知识、推理、编码、科学、语言、长上下文、安全等 | https://github.com/open-compass/opencompass | HTTP 200 | 根目录 LICENSE 可见 Apache-2.0 |
| OpenCompass 网站 | 平台与榜单入口 | https://opencompass.org.cn/ | HTTP 200 | — |
| OpenAI simple-evals | 用较简单的 zero-shot / CoT 设定复现若干公开基准；2025-07 起声明不再为新模型更新结果，仍托管 HealthBench、BrowseComp、SimpleQA 参考实现 | https://github.com/openai/simple-evals | HTTP 200 | MIT（Copyright 2024 OpenAI） |
| OpenAI evals | 更完整的 eval 框架与注册表 | https://github.com/openai/evals | HTTP 200 | 本轮未取 LICENSE 文件，协议待核 |
| LiveBench | 定期更新、强调少污染、有可核验答案的综合题 | https://github.com/LiveBench/LiveBench | HTTP 200 | Apache-2.0 |
| LiveBench 网站 | 榜单与说明 | https://livebench.github.io/ | HTTP 200 | — |

## 知识、考试与高难度问答

| 名称 | 常见测什么 | 已核地址 | 本轮状态 | 协议（若已看到） |
| --- | --- | --- | --- | --- |
| MMLU（hendrycks/test） | 多学科选择题，知识与理解 | https://github.com/hendrycks/test | HTTP 200 | 本轮未取 LICENSE 文件，协议待核 |
| GPQA | 研究生级别、较难靠检索蒙对的问答 | https://github.com/idavidrein/gpqa | HTTP 200 | 本轮未取 LICENSE 文件；有公开资料写 MIT，待核文件本身 |
| Humanity's Last Exam | 极高难度专家题 | https://github.com/centerforaisafety/hle | HTTP 200 | MIT（Copyright 2025 centerforaisafety） |
| C-Eval | 中文多学科考试题 | https://github.com/hkust-nlp/ceval | HTTP 200 | MIT |
| CMMLU | 中文多任务，含中国语境题目 | https://github.com/haonan-li/CMMLU | HTTP 200 | 页面可见声明为 CC BY-NC-SA 4.0；根目录 LICENSE 文件本轮 raw 为 404，细节待核 |
| AlignBench | 中文对齐、开放题，多维度打分 | https://github.com/THUDM/AlignBench | HTTP 200 | 本轮未取到根目录 LICENSE（raw 404），协议待核 |
| SuperCLUE | 中文综合能力，含客观题、开放题、Agent、安全等 | https://github.com/CLUEbenchmark/SuperCLUE | HTTP 200 | 本轮未取 LICENSE 文件，协议待核 |
| GAOKAO-Bench | 用高考题做评测 | https://github.com/OpenLMLab/GAOKAO-Bench | HTTP 200 | 本轮未取 LICENSE 文件，协议待核 |

## 编码与软件工程

| 名称 | 常见测什么 | 已核地址 | 本轮状态 | 协议（若已看到） |
| --- | --- | --- | --- | --- |
| HumanEval | 按规格写对代码函数 | https://github.com/openai/human-eval | HTTP 200 | MIT |
| LiveCodeBench | 持续收录竞赛编程题，减少污染 | https://github.com/livecodebench/LiveCodeBench | HTTP 200 | MIT（Copyright 2024 LiveCodeBench） |
| LiveCodeBench 网站 | 说明与榜单 | https://livecodebench.github.io/ | HTTP 200 | — |
| SWE-bench | 根据真实 GitHub issue 改仓库、提交补丁 | https://github.com/SWE-bench/SWE-bench | HTTP 200 | MIT |
| SWE-bench 网站 | 榜单 | https://www.swebench.com/ | HTTP 200 | — |
| SWE-bench-Live | 持续更新、多语言的类似任务 | https://github.com/microsoft/SWE-bench-Live | HTTP 200 | 本轮未取 LICENSE 文件，协议待核 |
| Aider polyglot-benchmark | 多语言编程练习集，用于编程助手横评 | https://github.com/Aider-AI/polyglot-benchmark | HTTP 200 | API 曾显示许可证字段为空，协议待核 |

## 工具、终端、代理与环境

| 名称 | 常见测什么 | 已核地址 | 本轮状态 | 协议（若已看到） |
| --- | --- | --- | --- | --- |
| Terminal-Bench（当前组织仓） | 在真实终端沙箱里做端到端任务 | https://github.com/harbor-framework/terminal-bench | HTTP 200 | 本轮未取 LICENSE 文件，协议待核 |
| 旧地址重定向 | `https://github.com/laude-institute/terminal-bench` 会跳到 Terminal-Bench 1.x 仓 | 最终地址 https://github.com/harbor-framework/terminal-bench-1 | HTTP 200，1 次重定向 | 引用时建议同时写清当前仓与旧地址跳转 |
| τ-bench | 工具、代理与用户多轮交互 | https://github.com/sierra-research/tau-bench | HTTP 200 | 本轮未取 LICENSE 文件，协议待核 |
| τ2-bench | 上述工作的后续版本 | https://github.com/sierra-research/tau2-bench | HTTP 200 | 本轮未取 LICENSE 文件，协议待核 |
| AgentBench | 把模型当作代理，在多种环境里评测 | https://github.com/THUDM/AgentBench | HTTP 200 | 本轮未取 LICENSE 文件，协议待核 |
| WebArena | 真实感网页环境里的自主代理 | https://github.com/web-arena-x/webarena | HTTP 200 | 本轮未取 LICENSE 文件，协议待核 |
| OSWorld | 真实计算机环境里的开放任务 | https://github.com/xlang-ai/OSWorld | HTTP 200 | 本轮未取 LICENSE 文件，协议待核 |
| Gorilla（函数调用相关研究与榜单所在仓） | 工具 / 函数调用 | https://github.com/ShishirPatil/gorilla | HTTP 200 | 本轮未单独核 berkeley-function-call-leaderboard 子目录页，子路径待核 |

## 对话比较类

| 名称 | 常见测什么 | 已核地址 | 本轮状态 |
| --- | --- | --- | --- |
| Arena-Hard-Auto | 自动对话比较 | https://github.com/Arena-OSS/arena-hard-auto | HTTP 200；`https://github.com/lmarena/arena-hard-auto` 会重定向到此；`https://github.com/lmsys/arena-hard-auto` 本轮 HTTP 404，不要用旧地址 |

## 网上常见手测（只说明类型，不作为拷贝源）

公开讨论里还常见一类「粘贴一段 prompt 看模型当场表现」的做法，例如：按规格写一段可视化前端、数字母、比较带点号的数字、中文校对或开放写作。这些多数不是单一官方题库。本套案例用原作短题覆盖同类测法，没有搬用他人仓库里的现成长 prompt。

## 核链时丢掉或未采用的地址

- `https://github.com/lmsys/arena-hard-auto`：HTTP 404，不用。
