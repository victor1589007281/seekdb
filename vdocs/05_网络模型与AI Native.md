# SeekDB 网络模型与 AI Native 特性

## 1. 网络架构概述

SeekDB 支持多种网络接口，满足不同应用场景的需求。

### 1.1 网络层次架构

```mermaid
graph TB
    subgraph "**客户端层**"
        style 客户端层 fill:#e1f5ff,stroke:#01579b,stroke-width:3px
        MYSQL["**MySQL 客户端**<br/>(JDBC/ODBC/mysql CLI)"]
        PYTHON["**Python SDK**<br/>(pyseekdb)"]
        AI["**AI 框架**<br/>(LangChain/LlamaIndex)"]
    end
    
    subgraph "**协议层**"
        style 协议层 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:3px
        PROTO["**MySQL 协议**<br/>(端口 2881)"]
        RPC["**RPC 协议**<br/>(内部通信)"]
        EMBED["**嵌入式接口**<br/>(C++ API)"]
    end
    
    subgraph "**网络框架层**"
        style 网络框架层 fill:#fff3e0,stroke:#e65100,stroke-width:3px
        EPOLL["**epoll/kqueue**<br/>(IO 多路复用)"]
        THREAD["**工作线程池**<br/>(Thread Pool)"]
        QUEUE["**任务队列**<br/>(Task Queue)"]
    end
    
    subgraph "**业务处理层**"
        style 业务处理层 fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
        SQL["**SQL 引擎**"]
        STORAGE["**存储引擎**"]
        TX["**事务管理**"]
    end
    
    MYSQL --> PROTO
    PYTHON --> PROTO
    PYTHON --> EMBED
    AI --> PYTHON
    
    PROTO --> EPOLL
    RPC --> EPOLL
    EMBED --> SQL
    
    EPOLL --> THREAD
    THREAD --> QUEUE
    QUEUE --> SQL
    
    SQL --> STORAGE
    SQL --> TX
    
    style MYSQL fill:#90caf9,stroke:#1565c0,stroke-width:2px
    style PYTHON fill:#90caf9,stroke:#1565c0,stroke-width:2px
    style AI fill:#90caf9,stroke:#1565c0,stroke-width:2px
    style PROTO fill:#ce93d8,stroke:#6a1b9a,stroke-width:2px
    style RPC fill:#ce93d8,stroke:#6a1b9a,stroke-width:2px
    style EMBED fill:#ce93d8,stroke:#6a1b9a,stroke-width:2px
    style EPOLL fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style THREAD fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style QUEUE fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style SQL fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style STORAGE fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style TX fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
```

---

## 2. MySQL 协议支持

### 2.1 连接建立流程

```mermaid
sequenceDiagram
    participant **MySQL客户端**
    participant **网络层**
    participant **认证模块**
    participant **会话管理**
    
    **MySQL客户端**->>**网络层**: 1. 连接请求 (TCP 2881)
    **网络层**->>**认证模块**: 2. Handshake Init
    **认证模块**-->>**MySQL客户端**: 3. 返回 Server Greeting<br/>(协议版本、字符集、能力标志)
    
    **MySQL客户端**->>**认证模块**: 4. 发送认证信息<br/>(用户名、密码、数据库)
    **认证模块**->>**认证模块**: 5. 验证凭证
    alt 认证成功
        **认证模块**->>**会话管理**: 6. 创建会话
        **会话管理**-->>**MySQL客户端**: 7. OK Packet (连接成功)
    else 认证失败
        **认证模块**-->>**MySQL客户端**: 8. ERROR Packet (拒绝连接)
    end
```

### 2.2 MySQL 兼容性

| **特性** | **支持程度** | **说明** |
|---------|-----------|---------|
| **SQL 语法** | 高度兼容 | 支持 MySQL 8.0 主要语法 |
| **协议版本** | MySQL 5.7/8.0 | 兼容大部分客户端 |
| **字符集** | UTF8/UTF8MB4 | 支持多语言 |
| **预处理语句** | ✅ 支持 | Prepared Statement |
| **存储过程** | ⚠️ 部分支持 | PL/SQL 扩展 |
| **触发器** | ✅ 支持 | Trigger 机制 |

---

## 3. Python 嵌入式模式

### 3.1 pyseekdb 架构

```mermaid
graph TB
    subgraph "**Python 应用进程**"
        style Python 应用进程 fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
        
        subgraph "**用户代码层**"
            style 用户代码层 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
            APP["**用户应用**<br/>(RAG/Search)"]
        end
        
        subgraph "**SDK 层**"
            style SDK 层 fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
            CLIENT["**pyseekdb.Client**"]
            COLLECTION["**Collection API**"]
            EMBED["**EmbeddingFunction**"]
        end
        
        subgraph "**C++ 绑定层**"
            style C++ 绑定层 fill:#81c784,stroke:#2e7d32,stroke-width:2px
            PYBIND["**pybind11**<br/>(Python ↔ C++)"]
        end
        
        subgraph "**SeekDB 引擎**"
            style SeekDB 引擎 fill:#66bb6a,stroke:#2e7d32,stroke-width:2px
            ENGINE["**SeekDB Core**<br/>(C++ 引擎)"]
        end
        
        subgraph "**本地存储**"
            style 本地存储 fill:#dcedc8,stroke:#2e7d32,stroke-width:2px
            FILE["**seekdb.db**<br/>(本地文件)"]
        end
    end
    
    APP --> CLIENT
    CLIENT --> COLLECTION
    CLIENT --> EMBED
    COLLECTION --> PYBIND
    PYBIND --> ENGINE
    ENGINE --> FILE
    
    style APP fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style CLIENT fill:#81c784,stroke:#2e7d32,stroke-width:2px
    style COLLECTION fill:#81c784,stroke:#2e7d32,stroke-width:2px
    style EMBED fill:#81c784,stroke:#2e7d32,stroke-width:2px
    style PYBIND fill:#66bb6a,stroke:#2e7d32,stroke-width:2px
    style ENGINE fill:#4caf50,stroke:#2e7d32,stroke-width:2px
    style FILE fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

### 3.2 使用示例

**代码位置**: `package/wheel/`

```python
import pyseekdb

# 嵌入式模式：数据库运行在 Python 进程内
client = pyseekdb.Client(
    path="./seekdb.db",  # 本地数据文件
    database="test"
)

# 创建 Collection（带向量索引）
collection = client.create_collection(
    name="documents",
    dimension=384  # 向量维度
)

# 插入数据
collection.add(
    ids=["id1", "id2"],
    documents=["AI search database", "Vector similarity"],
    embeddings=[[0.1, 0.2, ...], [0.3, 0.4, ...]],
    metadatas=[{"type": "intro"}, {"type": "tech"}]
)

# 向量搜索
results = collection.query(
    query_embeddings=[[0.15, 0.25, ...]],
    n_results=10
)

print(results)
```

---

## 4. AI Native 特性

### 4.1 AI Functions 架构

```mermaid
graph TB
    subgraph "**AI Functions 体系**"
        style AI Functions 体系 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:3px
        
        subgraph "**SQL 层**"
            style SQL 层 fill:#e1bee7,stroke:#6a1b9a,stroke-width:2px
            FUNC["**AI Functions**<br/>(SQL 内置函数)"]
        end
        
        subgraph "**模型管理**"
            style 模型管理 fill:#ce93d8,stroke:#6a1b9a,stroke-width:2px
            MGMT["**Model Manager**<br/>(模型注册与管理)"]
            CACHE["**Model Cache**<br/>(模型缓存)"]
        end
        
        subgraph "**推理引擎**"
            style 推理引擎 fill:#ba68c8,stroke:#6a1b9a,stroke-width:2px
            EMBED["**Embedding**<br/>(文本→向量)"]
            RERANK["**Reranker**<br/>(结果重排)"]
            LLM["**LLM Inference**<br/>(大模型推理)"]
        end
        
        subgraph "**模型后端**"
            style 模型后端 fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px
            LOCAL["**本地模型**<br/>(ONNX/TorchScript)"]
            REMOTE["**远程模型**<br/>(OpenAI/HuggingFace)"]
        end
    end
    
    FUNC --> MGMT
    MGMT --> CACHE
    MGMT --> EMBED
    MGMT --> RERANK
    MGMT --> LLM
    
    EMBED --> LOCAL
    EMBED --> REMOTE
    RERANK --> LOCAL
    RERANK --> REMOTE
    LLM --> REMOTE
    
    style FUNC fill:#e1bee7,stroke:#6a1b9a,stroke-width:2px
    style MGMT fill:#ce93d8,stroke:#6a1b9a,stroke-width:2px
    style CACHE fill:#ce93d8,stroke:#6a1b9a,stroke-width:2px
    style EMBED fill:#ba68c8,stroke:#6a1b9a,stroke-width:2px
    style RERANK fill:#ba68c8,stroke:#6a1b9a,stroke-width:2px
    style LLM fill:#ba68c8,stroke:#6a1b9a,stroke-width:2px
    style LOCAL fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px
    style REMOTE fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px
```

### 4.2 AI Functions 使用

#### 4.2.1 AI_EMBED() - 文本嵌入

```sql
-- 注册 Embedding 模型
CALL DBMS_AI_SERVICE.REGISTER_MODEL(
    model_name => 'text-embedding-ada-002',
    model_type => 'EMBEDDING',
    provider => 'OpenAI',
    api_key => 'sk-...'
);

-- 使用 AI_EMBED 生成向量
SELECT 
    id,
    content,
    AI_EMBED(content, 'text-embedding-ada-002') AS embedding
FROM articles;
```

#### 4.2.2 AI_RERANK() - 结果重排

```sql
-- 混合搜索 + Rerank
SELECT 
    title,
    content,
    l2_distance(embedding, query_vec) AS vec_score,
    MATCH(content) AGAINST('AI 搜索') AS fts_score
FROM articles
WHERE MATCH(content) AGAINST('AI 搜索')
ORDER BY AI_RERANK(content, 'What is AI search?', 'bge-reranker') DESC
LIMIT 10;
```

#### 4.2.3 AI_COMPLETE() - LLM 推理

```sql
-- 基于检索结果生成回答
SELECT AI_COMPLETE(
    CONCAT('根据以下内容回答问题：', GROUP_CONCAT(content SEPARATOR '\n')),
    'gpt-3.5-turbo'
) AS answer
FROM (
    SELECT content FROM articles
    WHERE MATCH(content) AGAINST('AI 原理')
    LIMIT 5
) AS context;
```

---

## 5. 向量索引技术

### 5.1 HNSW 索引

**代码位置**: `src/storage/vector_index/`

```mermaid
graph TB
    subgraph "**HNSW 索引结构**"
        style HNSW 索引结构 fill:#fce4ec,stroke:#880e4f,stroke-width:3px
        
        subgraph "**图结构**"
            style 图结构 fill:#f8bbd0,stroke:#c2185b,stroke-width:2px
            L2["**Layer 2**<br/>(顶层，稀疏)"]
            L1["**Layer 1**<br/>(中层)"]
            L0["**Layer 0**<br/>(底层，稠密)"]
        end
        
        subgraph "**索引参数**"
            style 索引参数 fill:#f48fb1,stroke:#c2185b,stroke-width:2px
            M["**M (连接数)**<br/>每层节点连接数"]
            EF["**efConstruction**<br/>构建时搜索范围"]
            EFS["**efSearch**<br/>查询时搜索范围"]
        end
    end
    
    L2 --> L1
    L1 --> L0
    
    style L2 fill:#f48fb1,stroke:#c2185b,stroke-width:2px
    style L1 fill:#f8bbd0,stroke:#c2185b,stroke-width:2px
    style L0 fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style M fill:#f48fb1,stroke:#c2185b,stroke-width:2px
    style EF fill:#f48fb1,stroke:#c2185b,stroke-width:2px
    style EFS fill:#f48fb1,stroke:#c2185b,stroke-width:2px
```

**创建向量索引**：

```sql
CREATE TABLE articles (
    id INT PRIMARY KEY,
    content TEXT,
    embedding VECTOR(384),
    VECTOR INDEX idx_vec (embedding) 
    WITH (
        DISTANCE=l2,        -- 距离函数：l2/cosine/inner_product
        TYPE=hnsw,          -- 索引类型
        LIB=vsag,           -- 向量库：vsag/faiss
        M=16,               -- HNSW 参数：连接数
        efConstruction=200  -- 构建时搜索范围
    )
);
```

### 5.2 向量搜索流程

```mermaid
sequenceDiagram
    participant **SQL引擎**
    participant **向量索引**
    participant **HNSW图**
    participant **存储引擎**
    
    **SQL引擎**->>**向量索引**: 1. 查询向量 [0.1, 0.2, ...]
    **向量索引**->>**HNSW图**: 2. 从顶层开始搜索
    
    loop 逐层搜索
        **HNSW图**->>**HNSW图**: 3. 计算距离，找最近邻
        **HNSW图**->>**HNSW图**: 4. 进入下一层
    end
    
    **HNSW图**-->>**向量索引**: 5. 返回候选结果 (Top-K)
    **向量索引**->>**存储引擎**: 6. 获取完整数据
    **存储引擎**-->>**SQL引擎**: 7. 返回结果集
```

---

## 6. 全文索引技术

### 6.1 倒排索引结构

**代码位置**: `src/storage/fts/`

```mermaid
graph TB
    subgraph "**倒排索引架构**"
        style 倒排索引架构 fill:#fff3e0,stroke:#e65100,stroke-width:3px
        
        subgraph "**分词器**"
            style 分词器 fill:#ffecb3,stroke:#e65100,stroke-width:2px
            JIEBA["**Jieba**<br/>(中文分词)"]
            IK["**IK**<br/>(中文分词)"]
            NGRAM["**Ngram**<br/>(N-gram 分词)"]
        end
        
        subgraph "**索引存储**"
            style 索引存储 fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
            DICT["**词典**<br/>(Term → TermID)"]
            POST["**Posting List**<br/>(TermID → [DocID, Pos, Freq])"]
        end
        
        subgraph "**相关性算法**"
            style 相关性算法 fill:#ffccbc,stroke:#d84315,stroke-width:2px
            BM25["**BM25**<br/>(相关性排序)"]
        end
    end
    
    JIEBA --> DICT
    IK --> DICT
    NGRAM --> DICT
    DICT --> POST
    POST --> BM25
    
    style JIEBA fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style IK fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style NGRAM fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style DICT fill:#ffab91,stroke:#ef6c00,stroke-width:2px
    style POST fill:#ffab91,stroke:#ef6c00,stroke-width:2px
    style BM25 fill:#ff8a65,stroke:#d84315,stroke-width:2px
```

**创建全文索引**：

```sql
CREATE TABLE articles (
    id INT PRIMARY KEY,
    content TEXT,
    FULLTEXT INDEX idx_fts (content) WITH PARSER ik
);

-- 全文搜索
SELECT title, content, 
       MATCH(content) AGAINST('AI 向量数据库') AS score
FROM articles
WHERE MATCH(content) AGAINST('AI 向量数据库')
ORDER BY score DESC
LIMIT 10;
```

---

## 7. 混合搜索

### 7.1 混合搜索架构

```mermaid
graph TB
    subgraph "**混合搜索流程**"
        style 混合搜索流程 fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
        
        A["**查询输入**<br/>文本 + 向量"]
        B["**向量搜索**<br/>(语义相似)"]
        C["**全文搜索**<br/>(关键词匹配)"]
        D["**标量过滤**<br/>(WHERE 条件)"]
        E["**结果融合**<br/>(RRF/加权融合)"]
        F["**Rerank**<br/>(重排序)"]
        G["**Top-K 结果**"]
    end
    
    A --> B
    A --> C
    A --> D
    B --> E
    C --> E
    D --> E
    E --> F
    F --> G
    
    style A fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style B fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style C fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style D fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style E fill:#dcedc8,stroke:#2e7d32,stroke-width:2px
    style F fill:#f0f4c3,stroke:#9e9d24,stroke-width:2px
    style G fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
```

### 7.2 混合搜索 SQL

```sql
-- 方式 1: RRF (Reciprocal Rank Fusion)
WITH vec_results AS (
    SELECT id, title, content,
           ROW_NUMBER() OVER (ORDER BY l2_distance(embedding, query_vec)) AS vec_rank
    FROM articles
    ORDER BY l2_distance(embedding, query_vec) LIMIT 100
),
fts_results AS (
    SELECT id, title, content,
           ROW_NUMBER() OVER (ORDER BY MATCH(content) AGAINST('AI') DESC) AS fts_rank
    FROM articles
    WHERE MATCH(content) AGAINST('AI')
    LIMIT 100
)
SELECT v.id, v.title, v.content,
       (1.0 / (60 + v.vec_rank) + 1.0 / (60 + f.fts_rank)) AS rrf_score
FROM vec_results v
JOIN fts_results f ON v.id = f.id
ORDER BY rrf_score DESC
LIMIT 10;

-- 方式 2: 加权融合
SELECT id, title, content,
       (0.7 * vec_score + 0.3 * fts_score) AS hybrid_score
FROM (
    SELECT id, title, content,
           l2_distance(embedding, query_vec) AS vec_score,
           MATCH(content) AGAINST('AI') AS fts_score
    FROM articles
    WHERE MATCH(content) AGAINST('AI')
) AS results
ORDER BY hybrid_score DESC
LIMIT 10;
```

---

## 8. 性能优化

### 8.1 网络优化

| **优化技术** | **实现** | **效果** |
|------------|---------|---------|
| **连接池** | 复用连接，减少握手开销 | 降低延迟 50% |
| **批量提交** | 多条 SQL 批量执行 | 提升吞吐 5x |
| **零拷贝** | sendfile/splice 系统调用 | 减少 CPU 消耗 30% |
| **压缩传输** | zstd 压缩结果集 | 减少网络流量 70% |

### 8.2 向量索引优化

| **参数** | **默认值** | **调优建议** | **影响** |
|---------|----------|------------|---------|
| **M (连接数)** | 16 | 高维向量增大到 32 | 提升 recall，增加内存 |
| **efConstruction** | 200 | 数据量大增大到 400 | 提升索引质量，构建变慢 |
| **efSearch** | 100 | 精度要求高增大到 200 | 提升 recall，查询变慢 |

---

## 9. 总结

### 9.1 关键技术

| **技术** | **实现** | **优势** |
|---------|---------|---------|
| **MySQL 兼容** | 协议完全兼容 | 无缝迁移 |
| **Python 嵌入** | pybind11 绑定 | 进程内运行，极致易用 |
| **AI Functions** | 内置 Embedding/Rerank/LLM | 简化 AI 开发 |
| **HNSW 索引** | 分层图结构 | 高性能向量搜索 |
| **混合搜索** | 向量 + 全文 + 标量 | 提升 RAG 准确性 |

### 9.2 代码位置

| **模块** | **目录** |
|---------|---------|
| 网络框架 | `src/observer/ob_srv_network_frame.h` |
| MySQL 协议 | `src/observer/mysql/` |
| Python SDK | `package/wheel/` |
| 向量索引 | `src/storage/vector_index/` |
| 全文索引 | `src/storage/fts/` |

---

## 10. 下一章导航

- ⬅️ 上一章：[Redo 与崩溃恢复](04_Redo与崩溃恢复.md)
- ➡️ 下一章：[使用场景与案例](06_使用场景与案例.md)

---

**文档版本**: v1.0  
**更新日期**: 2025-11-24  
**维护团队**: OceanBase SeekDB Team

