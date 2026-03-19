---
marp: true
theme: default
paginate: true
# header: 中期答辩
# footer: 陈宁杰 · 学号 · 学院
---

<style>
.good {
  color: #2e7d32;   /* 深绿：正向 / 提升 */
  font-weight: bold;
}
.bad {
  color: #c62828;   /* 深红：负向 / 退化 */
  font-weight: bold;
}
.neutral {
  color: #555555;   /* 中性灰 */
}
</style>


# 中期答辩汇报

**论文题目：**  
面向检索增强生成的高性能推理缓存系统

**汇报人：** 陈宁杰  
**导师：** 段翰聪  
**时间：** 2025 年 12 月

---

## 一、研究背景与研究问题

### 研究背景
- 检索增强生成（RAG）通过引入外部知识提升生成质量
- 在实际推理阶段仍存在明显性能瓶颈：
  1. 多段检索知识拼接导致 **输入文本过长且冗余**
  2. 检索结果作为一次性上下文注入，**Prefill 中间结果难以复用**
  3. 现有研究对 **知识库层面的冗余问题关注不足**

### 研究问题
- 如何降低 RAG 场景下长文本输入带来的 Prefill 计算开销？
- 如何使原本难以复用的 Prefill 中间结果具备可复用性？
- 在缓存规模增长的情况下，如何实现高效、可扩展的缓存管理？

---

## 二、系统总体架构设计

### 系统设计目标
- 减少 RAG 推理阶段的重复 Prefill 计算
- 在保证生成质量的前提下显著降低 TTFT
- 支持缓存规模增长与长期运行

### 系统整体架构
- 系统划分为两个阶段：
  - **离线阶段：数据预处理**
  - **在线阶段：RAG 推理与缓存复用**

---

<center>

![alt text](../fig/系统架构.jpg)

</center>

---

## 三、数据预处理阶段：离线处理流程

### 设计动机
- RAG 输入文本冗余度高
- Prefill 计算开销与输入 token 数量强相关

### 处理流程
- 使用 Prompt 驱动的 LLM 对原始知识数据进行：
  - 冗余信息去除（广告、无关描述等）
  - 核心内容精炼重写
- 对精炼文本进行 chunk 划分与向量化存储

### 效果
- 文本长度整体缩短约 50%
- 输入 token 数量显著减少

---

<center>

![alt text h:17cm](../fig/预处理.jpg)

</center>

---

## 四、在线服务阶段：缓存感知的 RAG 推理流程

### 核心思想
- 对检索得到的知识 chunk 对应的 KV Cache 进行结构化管理
- 避免对已处理知识重复执行 Prefill 计算

### 关键设计
- 基于前缀树（Trie）的 KV Cache 索引结构
- 支持：
  - chunk 级 KV Cache 管理
  - 必要的顺序重排
  - KV Cache 片段级复用

---

<center>

![alt text](../fig/在线服务.jpg)

</center>

---

## 五、实验设计与评估指标

### 实验环境
- CPU：Intel Xeon Gold 6154 × 2 (共72线程)
- GPU：RTX 3080 Ti × 4 （每卡12GB显存）
- 内存：125GB DDR4 RAM
- 磁盘：NVMe SSD 3.6 TB
- LLM：Qwen2.5-7B-Instruct、bge-base-zh-v1.5

### 评估指标
- 性能指标：TTFT（Mean / P50 / P99）
- 质量指标：BLEU、ROUGE-L、BERTScore
- 系统指标：缓存规模、显存占用

---

### 数据集选择
- 采用 **CRUD-RAG 中文公开数据集**
- 数据集基于新闻内容构建，时效性强
- 涵盖多种生成任务场景：
  - 文本续写
  - 知识密集型问答
  - 错误修正
  - 信息摘要

---

## 六、实验结果（一）：数据集未见性验证

<center>

| 任务类型 | 模型配置 | BLEU | ROUGE-L | BERTScore |
|---|---|---:|---:|---:|
| 单文档问答 | RAG | 32.4 | 49.9 | 86.1 |
|  | LLM 原生 | 20.1 <span class="bad">(-12.3)</span> | 38.9 <span class="bad">(-11.0)</span> | 79.2 <span class="bad">(-6.9)</span> |
| 2-doc 多文档 | RAG | 12.9 | 28.4 | 87.8 |
|  | LLM 原生 | 5.2 <span class="bad">(-7.7)</span> | 18.7 <span class="bad">(-9.7)</span> | 84.0 <span class="bad">(-3.8)</span> |
| 3-doc 多文档 | RAG | 11.9 | 27.2 | 88.4 |
|  | LLM 原生 | 5.0 <span class="bad">(-6.9)</span> | 19.0 <span class="bad">(-8.2)</span> | 85.0 <span class="bad">(-3.4)</span> |

</center>

**结论：** LLM 原生在所有任务上均显著退化 → 数据未见性成立 → 任务设置对外部知识具有明确依赖。

---

## 七、实验结果（二）：数据预处理效果（压缩比例）
<center>

![alt text h:15cm](../fig/compression.png)

</center>

--- 

<center>

| 指标 | 原始数据集 | 压缩后数据集 | 缩短幅度 |
|---|---:|---:|---:|
| 平均文本长度 | 696 | 336 | <span class="good">**51.7%**</span> |
| P50（中位数） | 654 | 298 | <span class="good">**54.4%**</span> |
| P99（尾长度） | 1778 | 832 | <span class="good">**53.2%**</span> |
| 总文本长度 | 73,798,945 | 35,617,093 | <span class="good">**51.8%**</span> |
| 文件总大小 (MB) | 195 | 96 | <span class="good">**50.8%**</span> |

</center>

**结论：** 预处理在均值与尾部均稳定压缩约 50%，从源头减少长文本输入。


---

## 八、实验结果（三）：预处理对回答质量的影响
<center>

| 任务类型 | 数据版本 | BLEU | ROUGE-L | BERTScore |
|---|---|---:|---:|---:|
| 单文档问答 | 原始 | 32.4 | 49.9 | 86.1 |
|  | 预处理后 | 32.7 <span class="good">(+0.3)</span> | 50.3 <span class="good">(+0.4)</span> | 85.2 <span class="bad">(-0.9)</span> |
| 2-doc 多文档 | 原始 | 12.9 | 28.4 | 87.8 |
|  | 预处理后 | 14.2 <span class="good">(+1.3)</span> | 30.2 <span class="good">(+1.8)</span> | 88.2 <span class="good">(+0.4)</span> |
| 3-doc 多文档 | 原始 | 11.9 | 27.2 | 88.4 |
|  | 预处理后 | 13.1 <span class="good">(+1.2)</span> | 28.9 <span class="good">(+1.7)</span> | 88.7 <span class="good">(+0.3)</span> |

</center>

**结论：** 所采用的数据预处理方法在有效压缩文本规模的同时，能够保持甚至略微提升 RAG 系统的生成质量。

---

## 九、实验结果（四）：预处理的性能收益

<center>

| 指标 | 统计 | 原始 | 预处理后 | 变化 |
|---|---|---:|---:|---:|
| 输入 Token | Mean | 4375 | 2533 | <span class="good">42.10% ↓</span> |
|  | P50 | 4357 | 2517 | <span class="good">42.23% ↓</span> |
|  | P99 | 5465 | 3632 | <span class="good">33.54% ↓</span> |
| TTFT (ms) | Mean | 1027.55 | 591.07 | <span class="good">42.48% ↓</span> |
|  | P50 | 1040.41 | 571.28 | <span class="good">45.10% ↓</span> |
|  | P99 | 1297.96 | 843.95 | <span class="good">34.98% ↓</span> |

</center>

**结论：** 输入规模下降直接带来 TTFT 的显著降低。

---

<center>

![alt text h:13cm](../fig/complete_time_comparison_boxplot.png)

</center>

**结论：** 预处理后 TTFT 的整体分布明显收窄，中位数显著降低，且高延迟异常值数量明显减少。


---

## 十、实验结果（五）：KV Cache 复用的质量影响

<center>

| 任务类型 | 设置 | BLEU | ROUGE-L | BERTScore |
|---|---|---:|---:|---:|
| 单文档问答 | 不复用 | 32.7 | 50.3 | 85.2 |
|  | 复用 | 32.6 <span class="bad">(-0.1)</span> | 50.6 <span class="good">(+0.3)</span> | 85.3 <span class="good">(+0.1)</span> |
| 2-doc 多文档 | 不复用 | 14.2 | 30.2 | 88.2 |
|  | 复用 | 14.2 <span class="neutral">(+0.0)</span> | 30.2 <span class="neutral">(+0.0)</span> | 88.3 <span class="good">(+0.1)</span> |
| 3-doc 多文档 | 不复用 | 13.1 | 28.9 | 88.7 |
|  | 复用 | 12.9 <span class="bad">(-0.2)</span> | 28.5 <span class="bad">(-0.4)</span> | 88.7 <span class="neutral">(+0.0)</span> |

</center>

**结论：** KV Cache 复用对生成质量影响极小，其影响程度处于语言模型生成结果的正常波动范围内。

---

## 十一、实验结果（六）：Chunk 顺序重排影响

<center>

| 任务类型 | 顺序 | BLEU | ROUGE-L | BERTScore |
|---|---|---:|---:|---:|
| 单文档问答 | 原始 | 32.7 | 50.3 | 85.2 |
|  | 打乱 | 32.1 <span class="bad">(-0.6)</span> | 49.8 <span class="bad">(-0.5)</span> | 85.4 <span class="good">(+0.2)</span> |
| 2-doc 多文档 | 原始 | 14.2 | 30.2 | 88.2 |
|  | 打乱 | 14.0 <span class="bad">(-0.2)</span> | 29.9 <span class="bad">(-0.3)</span> | 88.0 <span class="bad">(-0.2)</span> |
| 3-doc 多文档 | 原始 | 13.1 | 28.9 | 88.7 |
|  | 打乱 | 12.2 <span class="bad">(-0.9)</span> | 27.7 <span class="bad">(-1.2)</span> | 88.4 <span class="bad">(-0.3)</span> |

</center>

**结论：** 顺序变化影响有限，在可接受范围内。

---

## 十二、实验结果（七）：端到端性能评估
<center>

![alt text h:12cm](../fig/ttft_with_system.png)
</center>

在不启用 KV Cache 的情况下，TTFT 随输入 token 数量近似线性增长。本文提出的缓存系统在各个输入规模下均保持较低且稳定的 TTFT。

---

## 十三、实验结果（八）：显存使用情况与缓存规模统计

<center>

| 缓存查询数 | 已使用显存总量 (GiB) | 缓存节点数 | 缓存 token 数 |
|---:|---:|---:|---:|
| 0   | 16.0 | - | - |
| 20  | 21.7 <span class="good">(+5.7)</span> | 308  | 46,356 <span class="good">(+46,356)</span> |
| 40  | 23.6 <span class="good">(+1.9)</span> | 613  | 93,405 <span class="good">(+47,049)</span> |
| 60  | 27.0 <span class="good">(+3.4)</span> | 931  | 142,070 <span class="good">(+48,665)</span> |
| 80  | 29.7 <span class="good">(+2.7)</span> | 1,238 | 188,055 <span class="good">(+45,985)</span> |
| 100 | 32.8 <span class="good">(+3.1)</span> | 1,549 | 234,029 <span class="good">(+45,974)</span> |

</center>

---

<center>

![alt text h:13cm](../fig/memory.png)

</center>

**结论：** 缓存规模与显存占用随运行增长；Trie 节点与缓存 token 稳步扩张（资源增长可观测、可管理）。

---

## 十四、实验结果（九）：缓存规模影响分析

<center>

| 缓存查询数 | RAG_query Mean (ms) | RAG_query P50 (ms) | RAG_query P99 (ms) |
|---:|---:|---:|---:|
| 0   | - | - | - |
| 20  | 75.58 | 74.96 | 85.96 |
| 40  | 77.18 | 74.00 | 147.92 |
| 60  | 74.87 | 74.63 | 87.32 |
| 80  | 76.33 | 75.24 | 100.51 |
| 100 | 75.74 | 74.62 | 81.81 |

</center>

---

<center>

![alt text ](../fig/latency.png)

</center>

**结论：** Mean / P50 基本稳定在 ~75ms；P99 存在波动但未随缓存规模持续恶化。

---

## 十五、实验结果（十）：最差情况性能测试

<center>

![alt text h:10cm](../fig/ttft_disk_vs_without_kv.png)

</center>

**结论：** 即使在 KV Cache 完全落盘、引入磁盘 I/O 开销的情况下，系统的 TTFT 仍显著低于未启用 KV Cache 的基线方案。说明 Prefill 阶段重复计算的开销远高于磁盘加载 KVCache 所带来的额外延迟。

---

## 十六、不足与改进之处

### 当前工作的不足

- 论文层面对系统设计与实现的**系统化总结仍不充分**
  - 第三章目前主要描述了系统总体架构与模块间数据流
  - 数据预处理、KV Cache 缓存系统、多级缓存管理机制等
    **关键模块尚未展开详细设计说明**

- 部分核心机制仍以**工程实现为主**
  - 尚未以规范的算法形式进行抽象与表述
  - 方法层面的表达完整性仍有提升空间

---

- **缓存检索与 chunk 重排算法**
  - 当前已通过实验验证其可行性与质量稳定性
  - 但仍需在论文中以算法形式明确其设计思想与执行流程

- **缓存替换策略**
  - 实际采用基于访问频率与前缀深度的联合策略
  - 尚未在论文中进行系统性算法描述与分析

---

## 十七、后续工作计划

### 论文内容完善方向

- 系统性补充第三章内容：
  - 数据预处理模块的设计动机与实现细节
  - KV Cache 缓存系统的结构设计与复用流程
  - 多级缓存管理机制的工程权衡与实现策略

- 将关键机制**算法化表达**
  - 缓存检索与 chunk 重排算法
  - 基于访问频率与前缀深度的缓存替换策略
  - 通过伪代码与流程图增强可复现性

---

## 十八、总结

- 已完成：
  - 面向 RAG 推理阶段的高性能缓存系统设计与实现
  - 数据预处理与 KV Cache 复用机制的实验验证
  - 多组性能与稳定性评估实验

- 实验结果表明：
  - 所提出方法能够显著降低 TTFT
  - 在缓存规模增长及最差运行条件下仍具备良好稳定性

- 下一阶段将重点推进：
  - 系统设计的理论化与算法化总结
  - 学位论文的撰写、完善与定稿
