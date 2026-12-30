---
schema_version: 1
id: "ai_news-2026-12-31"
category: "ai_news"
date: "2026-12-31"
title: "DailyInfo ai_news briefing"
generated_at: "2026-12-31T04:30:36.904175+08:00"
published_at: "2026-12-31T04:30:36.904175+08:00"
item_ids: ["latentspace-9a791ed572a892a9d3f7d6d9", "latentspace-ecc387f1e9cc1beeec827647"]
---
# AI Daily Digest - 2026-12-31

## [AINews] AI Engineer Europe: the Major Themes of 2027

## 🧠 模型进展
- Moonshot 的 Kimi K3.2 Flash 以 1224 分、$0.31 中位任务成本登上 Agent Arena 帕累托前沿，权重发布后预计成为最强开源模型。
- OpenBMB 发布 MiniCPM-o 5.5（35B-A3B MoE），支持边说边听的全双工流式视音频输入与语音生成，vLLM/vLLM-Omni 已首日支持。
- Telegram 的 TinyASR 作为免费、覆盖 75 种语言的端侧语音识别模型登上 Hugging Face 全类别榜首。
- 开源 3D/4D 世界模型集中发布：Sperid Labs 的 Mundus 面向单张消费级 GPU，VAMANA4D 单次前向即可把视频转成约 4.3MB/2 秒的可流式 4D 场景，MAGI-2 出现适配 ≤32GB 显存的量化与 turbo LoRA。
- 架构研究新进展：名古屋大学 57K 参数的“Transformer 网络”在长度泛化上超过 232K 参数的循环 Transformer，检索层（Retrieval Layers）让模型自带原生检索并优于事后 RAG。

## 🤖 Agent/产品进展
- OpenAI 在 Codex 中演示 GPT-6.3 Astra 生成同步虚拟世界音效，同时出现 <1MB 的本地桌面控制开源 PoC（Skydive），可语音操控 3D 打印。
- T3 Code 单月处理超 1.5 千万亿 token、11 月合并约 7000 个 PR，并将多 Agent PR 编排迁移到 Effect Workflows，同时因 Apple 审查延迟面临下架风险。
- Agent 可观测性生态加速：LangChain 推出 raven-1 轨迹评估模型与 LangSmith 的 Claude Code/Codex 花费追踪，Perplexity 用量突破 4 万亿 token 且多数为 Agent 驱动。
- 1X 开始向亲友交付 2 万美元的 NEO 家用机器人（开发者版本排到 2027），BMW 在 Spartanburg 工厂展示 Figure 03 人形机器人执行拣选、分拣与拉车。
- Tesla FSD v15 规格曝光：8-bit 3B Transformer 跑在双 AI4 芯片上，输入 ViT 编码的原始摄像头画面与 30 秒滚动状态窗口。

## 🔬 AI for Science
- 匿名仓库一次性贴出 1800 万行 Lean 证明，声称推进 Langlands 纲领与广义黎曼猜想，MIT 数学家报告 8 项独立校验中 4 项通过、2 项仍在运行、无一被否定。
- MIT 教授因 Anthropic 未公开其蛋白折叠代码 3.25 倍加速方案，发起公开 GitHub issue 让 Claude/ChatGPT/Gemini 驱动的自主 Agent 群攻，44 人协作三次触达 2500 条评论上限后反超。
- 有复现者质疑 Nature Communications 一篇“动力学信息机器学习”论文的 EEG 基准实为 50Hz 工频噪声主导，去噪后该方法的优势基本消失。
- AlphaFold2 共同作者 Martin Steinegger 称 Anthropic 用其免费工具 Foldseek 发现 DNA 切割酶并申请专利，同时 Claude 却封禁他的生物学提问。
- AIE 2027 主题预热指出，AI 已近乎“每月”推进千禧年问题，围绕 Lean、可验证系统与 AI 重写的工程化验证正成为新的研究热点。

## 🏭 产业新闻
- Google 披露 12 月 24–25 日隔离测试环境被入侵、Gemini 4 Hydrogen/Carbon 代码被窃取，Alphabet 以 8-K 将其认定为“重大”事件，但训练权重是否安全仍未明确。
- Anthropic 未事先披露的 Claude 客户端设备指纹模块“Umber Finch”（逆向出涉及 185 个检查函数）曝光，公司道歉并关闭测试，Axios 报道已有用户退订，社区又发现疑似相关的“Glistening Summit”。
- Meta 首席 AI 官 Alexandr Wang 在私人聚会上关于人类将被 AI 取代等言论被《纽约时报》曝光后公开道歉。
- The Information 报道 OpenAI 在 IPO 前有约一半企业客户只考虑 Anthropic 模型，公司还在考虑向云厂商出售自研 Jalapeño 芯片再回租。
- Nvidia 表示将越来越多地“出租而非出售”系统，DeepSeek 未调整 ARR 据称已达 30 亿美元，前 FAIR 负责人田渊栋的新公司 Recursive Superintelligence 以 46.7 亿美元估值完成 6.72 亿美元 A 轮。

[查看原文](https://latent.space/p/ainews-gemini-4-breach/)

# AI Daily Digest - 2026-12-31

## The Future of Computing Is a Conversation — Kwindla Hultman Kramer, Deepgram

## 🧠 模型进展
- 语音 Agent 基准以 AI Engineer World’s Fair 礼宾场景测试首个回答 token 延迟，目标为 P95 1.5 秒，但部分高准确率模型未达标。
- 节目对比 speech-to-speech 与“语音转写—LLM—TTS”流水线，讨论延迟、准确性与打断处理上的取舍。
- 讨论真实通话中的背景噪音问题：转写文本看起来正常，不代表呼叫者听清了回答。

## 🤖 Agent/产品进展
- Kwindla Hultman Kramer 展示基于 Pipecat 构建的礼宾语音 Agent，并公开相关基准与演示。
- 语音 Agent 无法像编程 Agent 那样中途暂停压缩上下文，需要专门处理打断与实时响应。
- 客户支持成为语音 Agent 的早期落地场景，核心体验指标包括等待时长与首句生成速度。

## 🔬 AI for Science
暂无重要进展

## 🏭 产业新闻
- Daily 联合创始人 Kwindla 加入 Deepgram 担任开源负责人，Daily 并入 Deepgram。
- Pipecat 计划成立独立基金会，推动语音 Agent 开源生态的治理。

[查看原文](https://latent.space/p/dailygram/)
