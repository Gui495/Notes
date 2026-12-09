---
type: concept
status: budding
created: 2026-12-09
updated: 2026-12-09
sources:
  - https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning
  - https://mlflow.org/docs/latest/
  - https://onnx.ai/
  - https://docs.vllm.ai/
  - https://docs.nvidia.com/deeplearning/triton-inference-server-guide/
tags:
  - ai
  - mlops
  - deployment
provenance: external
---

MLOps 是把机器学习模型的**训练、评估、打包、部署、监控与回滚**工程化、自动化的实践集合；它让「模型上线」成为可重复的流水线，而不是一次性手工操作。

> 📌 来源性质：本页无 raw 素材，依据外部资料编写，待有 raw 素材时再收编。

## 为什么需要它

[[机器学习]] 的六步流程（获取数据 → 处理 → 特征 → 训练 → 评估 → 上线/迭代）里，教材通常把「上线」当终点；生产里它只是起点：

- 数据分布会漂移，昨天的准确率不代表今天；
- 模型文件、预处理代码、依赖版本必须一起版本化，否则无法复现；
- 线上要能灰度、回滚、A/B 对比；
- 训练与推理的特征处理必须一致，否则「训练好、上线崩」。

MLOps 与 DevOps 的区别在于多了 **数据与模型** 两类一等公民：数据版本、模型版本、实验记录、特征一致性、漂移监控。

## 生命周期

```mermaid
flowchart LR
    D["数据采集与校验"] --> F["特征工程"]
    F --> T["训练与调参"]
    T --> E["实验跟踪 / 模型登记"]
    E --> P["打包与导出"]
    P --> S["部署与推理服务"]
    S --> M["监控：延迟、错误、漂移"]
    M --> T
    M --> R["回滚 / 重训"]
```

Google Cloud 的 MLOps 文档把自动化程度分成三个层级：**手动（脚本 + 人工发布）→ 自动化流水线（训练与部署流水线）→ CI/CD/CT（持续训练）**。多数团队从第 1 层开始，先把「可复现」做好，再谈自动化。

## 训练侧：实验跟踪与模型登记

- **实验跟踪**：记录每次运行的数据版本、超参、指标、产物，支持横向对比；
- **模型登记（Model Registry）**：给模型分配版本与阶段（Staging/Production），记录谁在何时把哪个模型推上了生产；
- 常见工具：MLflow（跟踪 + 登记 + 打包），以及云厂商的托管实验服务。

没有实验跟踪时，调参很快会退化为「凭记忆改代码」，无法回答「这个 0.92 是哪次跑出来的」。

## 推理侧：导出、加速与服务

| 环节 | 工具 | 作用 |
|---|---|---|
| 模型交换格式 | ONNX | 跨框架的模型表示，便于用不同运行时加载 |
| 通用推理运行时 | ONNX Runtime | 在 CPU/GPU 上执行 ONNX 模型，支持图优化 |
| NVIDIA 专用优化 | TensorRT | 针对 NVIDIA GPU 的算子融合、量化、低精度推理 |
| 多框架推理服务 | Triton Inference Server | 同时托管多个模型/框架，提供动态批处理与并发 |
| 大模型推理服务 | vLLM | 面向 LLM 的高吞吐服务，核心是 PagedAttention 等显存管理 |
| API 封装 | FastAPI | 把模型包装成 HTTP 接口，自动生成文档与校验 |
| 实验/登记 | MLflow | 训练与上线之间的记录层 |

**关键区分**：ONNX/TensorRT 解决「怎么算得快」，Triton/vLLM 解决「怎么把模型稳定地服务出去」，FastAPI 解决「怎么暴露业务接口」，MLflow 解决「怎么记住是哪个模型」。它们不在同一层，常组合使用。

## 监控与漂移

上线后至少监控三类指标：

1. **服务指标**：QPS、延迟 P99、错误率、GPU/CPU 利用率；
2. **模型指标**：在线可得的准确率/召回率（有标签回流时）、置信度分布；
3. **数据指标**：输入特征分布偏移（data drift）、缺失率、异常值比例。

漂移不等于模型坏了，但意味着需要重训或重新评估。没有标签时，可以用代理指标（预测分布、置信度、人工抽检）。

## 常见坑

- 训练用 Python 3.10 / 推理用 3.9，依赖不一致；
- 预处理写在 notebook 里，线上重新实现一遍，特征口径不一致；
- 只存模型权重，不存代码与数据版本，无法复现；
- 直接上最新模型，没有灰度和回滚；
- 把「离线指标好」当成「线上没问题」。

## 与其他页面的关系

- 理论：[[机器学习]]（流程、评估、泛化）、[[深度学习]]（网络与训练）
- 学科入口：[[人工智能]]、[[Artificial_Intelligence]]
- 工程前置：[[容器化与容器编排]]（模型服务打包与部署）
- 全景分类：[[技术栈分类图谱]]

## 来源

- [MLOps: Continuous delivery and automation pipelines in machine learning](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)，访问日期 2026-12-09
- [MLflow Documentation](https://mlflow.org/docs/latest/)，访问日期 2026-12-09
- [ONNX](https://onnx.ai/)，访问日期 2026-12-09
- [vLLM Documentation](https://docs.vllm.ai/)，访问日期 2026-12-09
- [Triton Inference Server Guide](https://docs.nvidia.com/deeplearning/triton-inference-server-guide/)，访问日期 2026-12-09
