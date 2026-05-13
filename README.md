# RAG（检索增强生成）构建大纲

## 1. 核心概念理解
- RAG 是什么：LLM + 外部知识检索
- 与传统微调 (Fine-tuning) 的区别
- 典型应用场景：企业知识库、客服、文档问答、代码库问答

## 2. 文档处理（Ingestion 管道）

### 2.1 文档加载
- 多格式解析：PDF（PyPDF2 / pdfplumber）、Word、Markdown、HTML、图片 OCR
- 结构化数据处理：Excel、CSV、数据库导出

### 2.2 文档切分（Chunking）
- 为什么需要切分：上下文窗口限制 + 检索精度
- 切分策略：
  - **固定大小切分**：按 token/字符数，带 overlap
  - **语义切分**：按段落、章节、基于嵌入相似度边界
  - **递归切分**：按分隔符优先级递进（`\n\n` → `\n` → ` `）
  - **专用切分**：代码 AST 切分、Markdown 标题切分
- 关键参数：chunk_size、chunk_overlap
- Chunk 元数据：来源文件名、页码、位置、时间戳等

## 3. 向量化（Embedding）

### 3.1 嵌入模型选择
- 开源：BGE、GTE、E5、Jina Embeddings
- 商用：OpenAI text-embedding-3、Cohere Embed、Voyage AI
- 多语言模型的选择考量

### 3.2 批量化与成本
- 批量嵌入 API 调用
- 速率限制与重试策略
- 嵌入缓存：避免重复计算

## 4. 向量库（Vector Store）

### 4.1 选型对比

| 类型 | 代表 | 适用场景 |
|------|------|---------|
| 轻量/本地 | Chroma、FAISS | 原型、小规模 |
| 分布式 | Milvus、Qdrant、Weaviate | 生产、海量数据 |
| 托管服务 | Pinecone、Zilliz Cloud | 免运维 |
| 混合 | pgvector (PostgreSQL)、Elasticsearch | 已有基础设施 |

### 4.2 索引类型
- Flat（暴力搜索）
- IVF（倒排索引）
- HNSW（分层可导航小世界图）
- 量化 PQ/SQ 以压缩内存

### 4.3 元数据过滤
- 按标签、日期、来源预过滤缩小范围
- 多模态：同时存文本 + 图像向量，统一检索

## 5. 检索策略

### 5.1 基础检索
- 语义相似度搜索（Cosine / Dot Product / Euclidean）
- Top-K 与相似度阈值截断
- MMR（最大边际相关性）：兼顾相关性与多样性

### 5.2 高级检索
- **Hybrid Search**：Dense（向量）+ Sparse（BM25 / SPLADE），加权融合（RRF）
- **Multi-Stage Retrieval**：粗排（快速向量召回）→ 精排（Cross-Encoder Reranker）
- **Self-Query Retrieval**：LLM 将自然语言转结构化过滤条件
- **Multi-Vector Retrieval**：文档摘要向量 + 细粒度块向量的父子文档模式
- **Contextual Retrieval**：给每个 Chunk 添加文档级上下文前缀后再嵌入

## 6. 重排序（Reranking）
- 为什么需要：向量相似度 ≠ 语义相关性
- Cross-Encoder 模型：Cohere Rerank、BGE-Reranker、Jina Reranker
- 流程：检索 Top-N → 重排序 → 取 Top-K 送入 LLM
- Reranker 的性能与成本权衡

## 7. 生成（Generation）

### 7.1 Prompt 构建
```
系统提示：你是一个基于文档的问答助手。只用提供的上下文回答。
如果上下文中没有答案，明确说"不知道"。

上下文：
{retrieved_chunks}

问题：
{user_query}
```

### 7.2 关键技巧
- 引用溯源：让 LLM 标注答案来自哪个 Chunk
- System Prompt 的约束强度设计
- 长上下文的 Chunk 排序策略（相关性靠前 vs 按原文顺序）

## 8. 评估体系

### 8.1 检索评估
- **Hit Rate / Recall@K**：正确答案是否在召回结果中
- **MRR**（Mean Reciprocal Rank）：第一个正确答案的平均排名倒数
- **NDCG**：考虑排序质量的归一化指标

### 8.2 生成评估
- **忠实度**（Faithfulness）：答案是否基于检索到的上下文（而非幻觉）
- **答案相关性**（Answer Relevance）
- **上下文相关性**（Context Relevance）
- 常用框架：RAGAS、TruLens、DeepEval

### 8.3 端到端评估
- 人工标注 + 自动化指标结合
- 合成测试集：用 LLM 从文档自动生成问答对

## 9. 进阶话题

- **Agentic RAG**：多步推理、工具调用、自适应检索
- **Graph RAG**：知识图谱 + 向量检索结合
- **多模态 RAG**：图片、表格、公式的统一检索
- **实时 RAG**：流式索引更新，Webhook 驱动的增量同步
- **协作式 RAG**：引用->导航回原文，人工标注反馈闭环

## 10. 技术栈一览（Python 生态）

```
Ingestion:  LlamaIndex / LangChain / Unstructured
Embedding:  sentence-transformers / OpenAI API
Vector DB:  Chroma / Milvus / Qdrant / pgvector
Pipeline:   LlamaIndex / LangChain / Haystack
Reranking:  Cohere / FlagEmbedding
Eval:       RAGAS / TruLens
Serving:    FastAPI + streamlit / gradio / chainlit
```
