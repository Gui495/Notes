---
type: concept
status: budding
created: 2026-12-09
updated: 2026-12-09
sources:
  - https://arxiv.org/abs/2005.11401
  - https://www.anthropic.com/news/contextual-retrieval
  - https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview
tags:
  - ai
  - llm
  - rag
provenance: external
---

RAG（Retrieval-Augmented Generation，检索增强生成）是在生成前先从外部知识库检索相关片段，把它们放进模型上下文，再让模型基于这些片段作答；它把「知识」从模型参数里部分外置出来。

> 📌 来源性质：本页无 raw 素材，依据外部资料编写，待有 raw 素材时再收编。

## 原始论文的定义

Lewis 等人在 2020 年的论文中把 RAG 描述为：**参数化记忆**（预训练 seq2seq 模型） + **非参数化记忆**（维基百科的稠密向量索引，由神经检索器访问）结合，用于知识密集型任务。论文比较了两种形式：整段生成共用同一批检索段落，或每个 token 可用不同段落。

今天的工程界把 RAG 泛化为「检索 + 上下文注入 + 生成」的通用范式，不再限定具体模型结构。

## 标准流程

```mermaid
flowchart LR
    A["文档"] --> B["切分 chunk"]
    B --> C["embedding"]
    C --> D["向量索引"]
    Q["用户问题"] --> E["查询改写 / embedding"]
    E --> F["检索 top-k"]
    D --> F
    F --> G["重排 rerank"]
    G --> H["拼 prompt"]
    H --> I["LLM 生成"]
    I --> J["答案 + 引用"]
```

1. **切分**：按标题/段落/语义切块，块太大噪声多，太小丢上下文；
2. **索引**：embedding 模型把块转成向量，写入向量库（也常配合 BM25 关键词索引）；
3. **检索**：问题向量化后取 top-k，可先做查询改写/多路召回；
4. **重排**：用交叉编码器或规则把最相关的少量块排到前面；
5. **生成**：把块与问题拼成 prompt，要求模型「只依据给定材料回答，并给出处」；
6. **引用与校验**：返回答案时带来源，必要时做答案与引用的一致性检查。

## 关键设计点

| 问题 | 常见做法 |
|---|---|
| 召回不全 | 混合检索（向量 + BM25）、查询扩展、多路召回 |
| 排序不准 | rerank 模型、按时间/权限过滤 |
| 块切得差 | 按结构切、重叠窗口、上下文增强（给块补标题/摘要） |
| 答案不忠 | prompt 约束 + 引用 + 事后校验 |
| 知识更新 | 重建/增量索引，而不是重训模型 |
| 权限 | 检索前按用户权限过滤，不能只靠生成端 |

**上下文增强**：Anthropic 的 contextual retrieval 做法是给每个块生成一段「它在原文中讲什么」的上下文再索引，以减少断章取义；工程上也有给块补文档标题、章节路径的轻量版本。

## 与微调的分工

| | RAG | 微调（fine-tuning） |
|---|---|---|
| 改什么 | 模型能**看到**的知识 | 模型的**行为/风格/格式** |
| 更新成本 | 改索引即可 | 重新训练 |
| 可解释性 | 可给引用 | 难以追溯 |
| 适合 | 文档问答、政策/产品知识、时效内容 | 固定输出格式、领域语气、特定任务 |

两者可组合：先用微调让模型学会「怎么答」，再用 RAG 提供「答什么」。

## 评估

RAG 的评估要拆成两段：

- **检索**：Recall@k、Precision@k、MRR、命中率；
- **生成**：答案正确性、忠实度（是否只依据材料）、引用准确率、拒答率；
- **系统**：端到端延迟、token 成本、索引更新延迟。

只评「答案像不像」会掩盖检索失败：检索没召回，生成再流畅也是错的。

## 局限

- **检索质量决定上限**：索引里没有的内容，RAG 不会凭空知道；
- **多跳与全局问题**：需要跨多篇材料推理时，单次 top-k 往往不够；
- **长上下文不是替代品**：把所有文档塞进上下文成本高、易迷失，检索仍是必要的筛选；
- **注入与安全**：检索到的文档可能含恶意指令，要做内容隔离与权限控制。

## 与其他页面的关系

- 基础：[[深度学习]]、[[机器学习]]
- 学科语境：[[2026-10-27-大语言模型与低空经济]]、[[人工智能]]
- 工程侧：[[MLOps]]（索引与模型服务的部署、监控）
- 全景分类：[[技术栈分类图谱]]

## 来源

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (arXiv:2005.11401)](https://arxiv.org/abs/2005.11401)，访问日期 2026-12-09
- [Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)，访问日期 2026-12-09
- [RAG in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview)，访问日期 2026-12-09
