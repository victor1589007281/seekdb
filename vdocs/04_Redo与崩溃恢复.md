# SeekDB Redo 日志与崩溃恢复机制

## 1. 概述

SeekDB 通过 **Redo Log (重做日志)** 保证事务的 **持久性 (Durability)**，并在系统崩溃后通过 **日志回放 (Log Replay)** 恢复到一致性状态。

### 1.1 核心概念

| **概念** | **说明** | **作用** |
|---------|---------|---------|
| **Redo Log** | 记录事务修改操作的日志 | 崩溃后重新执行，恢复数据 |
| **WAL** | Write-Ahead Logging（预写日志） | 日志先于数据落盘 |
| **Checkpoint** | 数据刷盘的时间点 | 减少恢复时日志回放量 |
| **LSN** | Log Sequence Number（日志序列号） | 唯一标识日志位置 |

### 1.2 系统架构

```mermaid
graph TB
    subgraph "**Redo 日志系统架构**"
        style Redo 日志系统架构 fill:#fff9c4,stroke:#f57f17,stroke-width:3px
        
        subgraph "**日志生成**"
            style 日志生成 fill:#ffecb3,stroke:#f57f17,stroke-width:2px
            TX["**事务修改**<br/>INSERT/UPDATE/DELETE"]
            REDO["**Redo Log 生成**<br/>物理日志/逻辑日志"]
        end
        
        subgraph "**日志缓冲**"
            style 日志缓冲 fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
            BUF["**Log Buffer**<br/>内存缓冲区"]
            BATCH["**Group Commit**<br/>批量提交"]
        end
        
        subgraph "**日志持久化**"
            style 日志持久化 fill:#ffccbc,stroke:#d84315,stroke-width:2px
            FILE["**Log File**<br/>日志文件"]
            FSYNC["**fsync()**<br/>强制刷盘"]
        end
        
        subgraph "**崩溃恢复**"
            style 崩溃恢复 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
            RESTART["**系统重启**"]
            REPLAY["**日志回放**<br/>Redo Apply"]
            CKPT["**Checkpoint**<br/>恢复起点"]
        end
    end
    
    TX --> REDO
    REDO --> BUF
    BUF --> BATCH
    BATCH --> FILE
    FILE --> FSYNC
    
    RESTART --> CKPT
    CKPT --> REPLAY
    REPLAY --> FILE
    
    style TX fill:#fff59d,stroke:#f9a825,stroke-width:2px
    style REDO fill:#fff59d,stroke:#f9a825,stroke-width:2px
    style BUF fill:#ffcc80,stroke:#ef6c00,stroke-width:2px
    style BATCH fill:#ffcc80,stroke:#ef6c00,stroke-width:2px
    style FILE fill:#ffab91,stroke:#d84315,stroke-width:2px
    style FSYNC fill:#ffab91,stroke:#d84315,stroke-width:2px
    style RESTART fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style REPLAY fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style CKPT fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
```

---

## 2. Redo Log 结构

### 2.1 日志记录格式

每条 Redo Log 记录包含以下字段：

```mermaid
graph LR
    subgraph "**Redo Log 记录结构**"
        style Redo Log 记录结构 fill:#fff3e0,stroke:#e65100,stroke-width:3px
        A["**Header**<br/>(16 bytes)"]
        B["**Log Type**<br/>(4 bytes)"]
        C["**Trans ID**<br/>(8 bytes)"]
        D["**Table ID**<br/>(8 bytes)"]
        E["**LSN**<br/>(8 bytes)"]
        F["**Data**<br/>(变长)"]
        G["**Checksum**<br/>(4 bytes)"]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    
    style A fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style B fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style C fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style D fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style E fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style F fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style G fill:#ffcc80,stroke:#e65100,stroke-width:2px
```

**字段说明**：

| **字段** | **大小** | **说明** |
|---------|---------|---------|
| `header` | 16 bytes | 魔数 + 版本号 |
| `log_type` | 4 bytes | 日志类型（INSERT/UPDATE/DELETE/DDL/COMMIT） |
| `trans_id` | 8 bytes | 事务 ID |
| `table_id` | 8 bytes | 表 ID |
| `lsn` | 8 bytes | 日志序列号 (Log Sequence Number) |
| `data` | 变长 | 具体修改内容（行数据/索引变更） |
| `checksum` | 4 bytes | CRC32 校验和 |

### 2.2 日志类型

**代码位置**: `src/logservice/ob_log_base_type.h`

| **日志类型** | **说明** | **示例** |
|------------|---------|---------|
| **REDO_LOG** | 数据修改日志 | INSERT user VALUES (1, 'Alice', 25) |
| **PREPARE_LOG** | 事务预提交日志 | Two-Phase Commit Prepare |
| **COMMIT_LOG** | 事务提交日志 | COMMIT (commit_scn=100) |
| **ABORT_LOG** | 事务回滚日志 | ROLLBACK |
| **DDL_LOG** | DDL 变更日志 | CREATE TABLE / ALTER TABLE |

### 2.3 物理日志 vs 逻辑日志

| **类型** | **记录内容** | **优点** | **缺点** | **使用场景** |
|---------|-----------|---------|---------|------------|
| **物理日志** | 数据页的二进制变更 | 回放快速 | 日志量大 | MemTable → SSTable |
| **逻辑日志** | SQL 操作语义 | 日志量小，跨版本兼容 | 回放慢 | 跨机复制、备份恢复 |

**SeekDB 采用混合方式**：
- **MemTable 修改**：物理日志（字节级变更）
- **事务提交**：逻辑日志（事务元数据）

---

## 3. WAL (Write-Ahead Logging)

### 3.1 WAL 原则

**核心规则**：
1. **日志先行**：Redo Log 必须在数据落盘前写入磁盘
2. **原子提交**：事务提交 = Redo Log 持久化完成
3. **顺序写入**：日志按 LSN 顺序写入，保证幂等性

### 3.2 写入流程

```mermaid
sequenceDiagram
    participant **事务**
    participant **MemTable**
    participant **Log Buffer**
    participant **Log File**
    participant **Disk**
    
    rect rgb(255, 243, 224)
    Note over 事务,Disk: **阶段 1: 写入 MemTable（内存）**
    **事务**->>**MemTable**: 1. 写入数据 (未持久化)
    **MemTable**-->>**事务**: 写入成功
    end
    
    rect rgb(232, 245, 233)
    Note over 事务,Disk: **阶段 2: 写入 Redo Log（WAL）**
    **事务**->>**Log Buffer**: 2. 追加 Redo Log
    **Log Buffer**->>**Log File**: 3. 批量写入文件
    **Log File**->>**Disk**: 4. fsync() 强制刷盘
    **Disk**-->>**Log File**: 持久化完成
    **Log File**-->>**事务**: 日志已持久化
    end
    
    rect rgb(230, 245, 255)
    Note over 事务,Disk: **阶段 3: 事务提交**
    **事务**->>**事务**: 5. 标记事务为已提交
    **事务**-->>**事务**: COMMIT 成功
    end
    
    rect rgb(255, 248, 225)
    Note over 事务,Disk: **阶段 4: 异步刷盘数据（后台）**
    **MemTable**->>**MemTable**: 6. MemTable 满后触发 Flush
    **MemTable**->>**Disk**: 7. 刷盘到 SSTable
    **Disk**-->>**MemTable**: 刷盘完成
    end
```

**关键点**：
- **步骤 1-2**：数据写入内存，速度快
- **步骤 3-4**：日志落盘，保证持久性（事务提交的阻塞点）
- **步骤 5**：事务提交成功返回
- **步骤 6-7**：数据异步刷盘，不阻塞事务

---

## 4. Log Buffer 与批量提交

### 4.1 Log Buffer 结构

**代码位置**: `src/logservice/palf/log_writer_utils.h`

```mermaid
graph TB
    subgraph "**Log Buffer 架构**"
        style Log Buffer 架构 fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
        
        subgraph "**内存缓冲区**"
            style 内存缓冲区 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
            BUF1["**Buffer 1**<br/>(8 MB)"]
            BUF2["**Buffer 2**<br/>(8 MB)"]
        end
        
        subgraph "**双缓冲机制**"
            style 双缓冲机制 fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
            ACTIVE["**Active Buffer**<br/>写入中"]
            FLUSHING["**Flushing Buffer**<br/>刷盘中"]
        end
        
        subgraph "**磁盘文件**"
            style 磁盘文件 fill:#dcedc8,stroke:#2e7d32,stroke-width:2px
            FILE["**Log File**<br/>(64 MB/文件)"]
        end
    end
    
    BUF1 -->|切换| ACTIVE
    BUF2 -->|切换| FLUSHING
    FLUSHING --> FILE
    
    style BUF1 fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style BUF2 fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style ACTIVE fill:#81c784,stroke:#2e7d32,stroke-width:2px
    style FLUSHING fill:#aed581,stroke:#2e7d32,stroke-width:2px
    style FILE fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

### 4.2 Group Commit (批量提交)

**原理**：多个事务的日志在同一批次 fsync，减少磁盘 IO。

```mermaid
sequenceDiagram
    participant **TX1** as **事务 1**
    participant **TX2** as **事务 2**
    participant **TX3** as **事务 3**
    participant **Log Buffer**
    participant **Disk**
    
    par 并发写入 Log Buffer
        **TX1**->>**Log Buffer**: 1a. 追加日志 (LSN=100)
        **TX2**->>**Log Buffer**: 1b. 追加日志 (LSN=101)
        **TX3**->>**Log Buffer**: 1c. 追加日志 (LSN=102)
    end
    
    **Log Buffer**->>**Log Buffer**: 2. 累积到阈值 (1 MB) 或超时 (10 ms)
    **Log Buffer**->>**Disk**: 3. 批量 fsync (LSN 100-102)
    **Disk**-->>**Log Buffer**: 4. 持久化完成
    
    par 并发返回提交结果
        **Log Buffer**-->>**TX1**: 5a. 提交成功
        **Log Buffer**-->>**TX2**: 5b. 提交成功
        **Log Buffer**-->>**TX3**: 5c. 提交成功
    end
```

**性能提升**：
- **单事务提交**：1 个事务 = 1 次 fsync → **1000 TPS** (假设 fsync 耗时 1ms)
- **批量提交 (10 事务/批)**：10 个事务 = 1 次 fsync → **10000 TPS**

### 4.3 触发刷盘条件

| **条件** | **阈值** | **说明** |
|---------|---------|---------|
| **日志量** | 1 MB | Buffer 累积 1 MB 日志 |
| **时间** | 10 ms | 最长等待 10 ms |
| **事务提交** | 立即 | 事务显式 COMMIT |
| **Buffer 满** | 8 MB | Buffer 写满强制刷盘 |

---

## 5. Checkpoint 机制

### 5.1 Checkpoint 作用

**Checkpoint (检查点)** 是数据刷盘的标记点，作用：

1. **减少恢复时间**：恢复只需回放 Checkpoint 之后的日志
2. **释放日志空间**：Checkpoint 之前的日志可以删除
3. **保证一致性**：Checkpoint 之前的数据已经持久化

### 5.2 Checkpoint 类型

| **类型** | **触发条件** | **数据刷盘范围** | **恢复起点** |
|---------|-----------|----------------|------------|
| **Fuzzy Checkpoint** | 定期触发（默认 10 分钟） | 部分 MemTable | 最早未刷盘的日志 |
| **Full Checkpoint** | 系统关闭时 | 全部 MemTable | 无需恢复 |

### 5.3 Checkpoint 流程

```mermaid
sequenceDiagram
    participant **后台线程**
    participant **MemTable**
    participant **SSTable**
    participant **Checkpoint Manager**
    participant **Log File**
    
    rect rgb(232, 245, 233)
    Note over 后台线程,Log File: **阶段 1: 数据刷盘**
    **后台线程**->>**MemTable**: 1. 选择 Frozen MemTable
    **MemTable**->>**SSTable**: 2. 刷盘到 SSTable
    **SSTable**->>**SSTable**: 3. fsync() 持久化
    **SSTable**-->>**后台线程**: 刷盘完成
    end
    
    rect rgb(255, 243, 224)
    Note over 后台线程,Log File: **阶段 2: 记录 Checkpoint**
    **后台线程**->>**Checkpoint Manager**: 4. 记录 Checkpoint LSN
    **Checkpoint Manager**->>**Checkpoint Manager**: 5. 更新 Super Block<br/>(checkpoint_lsn=500)
    **Checkpoint Manager**->>**Log File**: 6. 持久化 Super Block
    **Log File**-->>**Checkpoint Manager**: 持久化完成
    end
    
    rect rgb(230, 245, 255)
    Note over 后台线程,Log File: **阶段 3: 清理旧日志**
    **Checkpoint Manager**->>**Log File**: 7. 删除 LSN < 500 的日志
    **Log File**-->>**Checkpoint Manager**: 清理完成
    end
```

### 5.4 Super Block

**Super Block** 是存储系统元数据的特殊块，记录 Checkpoint 信息：

```cpp
struct SuperBlock {
    uint64_t magic;              // 魔数：0xOBDB
    uint64_t version;            // 版本号
    uint64_t checkpoint_lsn;     // Checkpoint 时的 LSN
    uint64_t checkpoint_scn;     // Checkpoint 时的 SCN
    uint64_t create_timestamp;   // 创建时间
    uint64_t modify_timestamp;   // 修改时间
    char data_dir[256];          // 数据目录路径
    uint32_t checksum;           // CRC32 校验和
};
```

**存储位置**：数据目录的固定位置（`seekdb.db/super_block`）

---

## 6. 崩溃恢复流程

### 6.1 恢复状态机

```mermaid
stateDiagram-v2
    [*] --> **系统崩溃**: 断电/进程崩溃
    **系统崩溃** --> **重启**: 启动 Observer
    **重启** --> **加载 Super Block**: 读取 Checkpoint LSN
    **加载 Super Block** --> **扫描日志文件**: 定位恢复起点
    **扫描日志文件** --> **回放日志**: Redo Apply
    **回放日志** --> **恢复完成**: 系统一致性
    **恢复完成** --> [*]: 对外提供服务
    
    note right of **回放日志**
        **回放内容**:
        - MemTable 重建
        - 索引重建
        - 事务状态恢复
    end note
```

### 6.2 详细恢复流程

```mermaid
sequenceDiagram
    participant **系统启动**
    participant **Super Block**
    participant **Log Service**
    participant **MemTable**
    participant **Transaction**
    participant **Index**
    
    rect rgb(255, 243, 224)
    Note over 系统启动,Index: **阶段 1: 加载元数据**
    **系统启动**->>**Super Block**: 1. 读取 Super Block
    **Super Block**-->>**系统启动**: checkpoint_lsn=500
    **系统启动**->>**Log Service**: 2. 定位日志文件<br/>(从 LSN=500 开始)
    **Log Service**-->>**系统启动**: 日志就绪
    end
    
    rect rgb(232, 245, 233)
    Note over 系统启动,Index: **阶段 2: 回放日志**
    loop 遍历日志记录 (LSN 500 → 最新)
        **Log Service**->>**Log Service**: 3. 读取日志记录
        alt 数据修改日志 (REDO_LOG)
            **Log Service**->>**MemTable**: 4a. 写入 MemTable
        else 事务提交日志 (COMMIT_LOG)
            **Log Service**->>**Transaction**: 4b. 恢复事务状态
        else 索引修改日志 (INDEX_LOG)
            **Log Service**->>**Index**: 4c. 重建索引
        end
    end
    **Log Service**-->>**系统启动**: 日志回放完成
    end
    
    rect rgb(230, 245, 255)
    Note over 系统启动,Index: **阶段 3: 一致性检查**
    **系统启动**->>**MemTable**: 5. 验证数据完整性
    **MemTable**-->>**系统启动**: 检查通过
    **系统启动**->>**Transaction**: 6. 清理未提交事务
    **Transaction**-->>**系统启动**: 清理完成
    **系统启动**-->>**系统启动**: 恢复完成，对外提供服务
    end
```

### 6.3 恢复场景分析

#### 场景 1: 正常关闭后重启

| **步骤** | **状态** | **操作** |
|---------|---------|---------|
| 1 | 关闭前 Full Checkpoint | 所有数据已刷盘 |
| 2 | checkpoint_lsn = 最新 LSN | 无需回放日志 |
| 3 | 重启 | 直接加载数据 |

**恢复时间**：< 1 秒

#### 场景 2: 进程崩溃（有未刷盘数据）

| **步骤** | **状态** | **操作** |
|---------|---------|---------|
| 1 | 崩溃时 checkpoint_lsn = 500 | MemTable 部分未刷盘 |
| 2 | 最新 LSN = 1000 | 需回放 LSN 500-1000 |
| 3 | 重启 + 日志回放 | 恢复未提交数据 |

**恢复时间**：取决于日志量（约 1000 条/秒）

#### 场景 3: 磁盘损坏（日志损坏）

| **步骤** | **状态** | **操作** |
|---------|---------|---------|
| 1 | 日志文件 Checksum 失败 | 检测到损坏 |
| 2 | 回放到损坏位置停止 | 部分数据丢失 |
| 3 | 从备份恢复（如有） | 恢复到备份时间点 |

**恢复时间**：取决于备份策略

---

## 7. 日志管理

### 7.1 日志文件组织

**代码位置**: `src/logservice/palf/`

```mermaid
graph TB
    subgraph "**日志文件结构**"
        style 日志文件结构 fill:#fff9c4,stroke:#f57f17,stroke-width:3px
        
        subgraph "**日志目录**"
            style 日志目录 fill:#ffecb3,stroke:#f57f17,stroke-width:2px
            DIR["**/var/lib/seekdb/clog/**"]
        end
        
        subgraph "**日志文件**"
            style 日志文件 fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
            F1["**log.00001**<br/>(64 MB)"]
            F2["**log.00002**<br/>(64 MB)"]
            F3["**log.00003**<br/>(64 MB)"]
        end
        
        subgraph "**归档日志**"
            style 归档日志 fill:#ffccbc,stroke:#d84315,stroke-width:2px
            ARCH["**archived_logs/**"]
        end
    end
    
    DIR --> F1
    DIR --> F2
    DIR --> F3
    F1 -->|满后归档| ARCH
    
    style DIR fill:#fff59d,stroke:#f9a825,stroke-width:2px
    style F1 fill:#ffcc80,stroke:#ef6c00,stroke-width:2px
    style F2 fill:#ffcc80,stroke:#ef6c00,stroke-width:2px
    style F3 fill:#ffcc80,stroke:#ef6c00,stroke-width:2px
    style ARCH fill:#ffab91,stroke:#d84315,stroke-width:2px
```

### 7.2 日志滚动 (Log Rotation)

**触发条件**：
- 日志文件写满 (64 MB)
- 创建新文件继续写入

**滚动流程**：
```mermaid
sequenceDiagram
    participant **Log Writer**
    participant **当前文件** as **log.00001**
    participant **新文件** as **log.00002**
    participant **归档服务**
    
    **Log Writer**->>**当前文件**: 1. 写入日志
    **当前文件**->>**当前文件**: 2. 文件达到 64 MB
    **当前文件**-->>**Log Writer**: 文件已满
    
    **Log Writer**->>**新文件**: 3. 创建 log.00002
    **新文件**-->>**Log Writer**: 新文件就绪
    
    **Log Writer**->>**Log Writer**: 4. 切换到新文件
    **Log Writer**->>**归档服务**: 5. 通知归档旧文件
    **归档服务**->>**当前文件**: 6. 移动到 archived_logs/
```

### 7.3 日志清理策略

| **策略** | **触发条件** | **清理范围** |
|---------|------------|------------|
| **Checkpoint 清理** | 新 Checkpoint 生成 | 删除 LSN < checkpoint_lsn 的日志 |
| **磁盘空间清理** | 磁盘使用率 > 80% | 删除最旧的归档日志 |
| **备份清理** | 备份完成 | 删除已备份的归档日志 |

---

## 8. 高可用与备份

### 8.1 备份原理

**代码位置**: `src/storage/backup/`

```mermaid
graph LR
    subgraph "**备份流程**"
        style 备份流程 fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
        A["**数据快照**<br/>(SSTable)"]
        B["**增量日志**<br/>(Redo Log)"]
        C["**备份归档**<br/>(备份存储)"]
    end
    
    A --> C
    B --> C
    
    style A fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style B fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style C fill:#dcedc8,stroke:#2e7d32,stroke-width:2px
```

**备份类型**：
- **全量备份**：备份所有 SSTable + Checkpoint
- **增量备份**：备份增量 Redo Log

### 8.2 恢复备份

**恢复流程**：
1. 加载全量备份（SSTable）
2. 回放增量日志（从备份时间点到最新）
3. 验证数据一致性

---

## 9. 性能优化

### 9.1 日志压缩

**压缩算法**：LZ4（快速压缩，适合实时日志）

| **指标** | **未压缩** | **压缩后** | **压缩比** |
|---------|----------|----------|----------|
| 日志大小 | 100 MB | 30 MB | 3.3:1 |
| 写入速度 | 1000 MB/s | 800 MB/s (含压缩) | -20% |
| 磁盘占用 | 高 | 低（节省 70%） | - |

### 9.2 并行回放

**多线程回放日志**：
- 不同表的日志可并行回放
- 相同表的日志串行回放（保证顺序）

```mermaid
graph LR
    subgraph "**并行回放**"
        style 并行回放 fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
        LOG["**日志队列**"]
        T1["**回放线程 1**<br/>(table_1)"]
        T2["**回放线程 2**<br/>(table_2)"]
        T3["**回放线程 3**<br/>(table_3)"]
    end
    
    LOG --> T1
    LOG --> T2
    LOG --> T3
    
    style LOG fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style T1 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style T2 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style T3 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

**恢复时间对比**：

| **日志量** | **串行回放** | **并行回放 (4 线程)** | **加速比** |
|----------|------------|---------------------|----------|
| 1 GB | 10 秒 | 3 秒 | 3.3x |
| 10 GB | 100 秒 | 30 秒 | 3.3x |

---

## 10. 监控与诊断

### 10.1 关键指标

| **指标** | **说明** | **监控阈值** |
|---------|---------|------------|
| **日志写入速度** | MB/s | > 100 MB/s |
| **fsync 延迟** | 毫秒 | < 10 ms |
| **日志积压量** | 未刷盘日志大小 | < 1 GB |
| **恢复时间** | 秒 | < 60 秒 |

### 10.2 日志诊断命令

**代码位置**: `tools/ob_admin/`

```bash
# 查看日志文件信息
ob_admin clog_tool dump_log -f log.00001

# 验证日志完整性
ob_admin clog_tool verify -d /var/lib/seekdb/clog/

# 查看 Checkpoint 信息
ob_admin clog_tool show_checkpoint
```

---

## 11. 总结

### 11.1 关键技术

| **技术** | **实现** | **优势** |
|---------|---------|---------|
| **WAL** | 日志先行 | 保证持久性 |
| **Group Commit** | 批量 fsync | 提升吞吐量 10x |
| **Checkpoint** | 定期数据刷盘 | 减少恢复时间 |
| **日志压缩** | LZ4 压缩 | 节省磁盘 70% |
| **并行回放** | 多线程回放 | 恢复速度提升 3x |

### 11.2 代码位置

| **模块** | **目录** |
|---------|---------|
| 日志服务 | `src/logservice/` |
| PALF | `src/logservice/palf/` |
| Checkpoint | `src/storage/checkpoint/` |
| 崩溃恢复 | `src/observer/ob_server_struct.h` |

---

## 12. 下一章导航

- ⬅️ 上一章：[事务与 MVCC 机制](03_事务与MVCC.md)
- ➡️ 下一章：[复制与高可用方案](05_复制与高可用.md)

---

**文档版本**: v1.0  
**更新日期**: 2025-11-24  
**维护团队**: OceanBase SeekDB Team

