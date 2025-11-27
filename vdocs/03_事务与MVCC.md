# SeekDB 事务系统与 MVCC 机制

## 1. 事务系统概述

SeekDB 基于 OceanBase 单机版事务引擎，提供完整的 **ACID** 保证，支持 **快照隔离 (Snapshot Isolation)** 和 **可串行化 (Serializable)** 隔离级别。

### 1.1 ACID 特性

| **特性** | **实现机制** | **技术细节** |
|---------|-----------|------------|
| **Atomicity（原子性）** | Redo Log + Undo Log | 事务要么全部成功，要么全部回滚 |
| **Consistency（一致性）** | 约束检查 + 触发器 | 保证数据完整性 |
| **Isolation（隔离性）** | MVCC + 锁机制 | 多版本并发控制，读写不阻塞 |
| **Durability（持久性）** | Redo Log 持久化 | 事务提交后日志先落盘 |

### 1.2 事务架构

```mermaid
graph TB
    subgraph "**事务管理架构**"
        style 事务管理架构 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:3px
        
        subgraph "**客户端接口**"
            style 客户端接口 fill:#e1f5ff,stroke:#01579b,stroke-width:2px
            CLI["**客户端**<br/>BEGIN/COMMIT/ROLLBACK"]
        end
        
        subgraph "**事务服务层**"
            style 事务服务层 fill:#fff3e0,stroke:#e65100,stroke-width:2px
            TXSVC["**TransService**<br/>事务服务"]
            TXDESC["**TxDesc**<br/>事务描述符"]
            TXCTX["**TxCtx**<br/>事务上下文"]
        end
        
        subgraph "**MVCC 层**"
            style MVCC 层 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
            MVCC["**MVCC Engine**<br/>多版本引擎"]
            SNAPSHOT["**Snapshot**<br/>快照管理"]
            VERSION["**Version Chain**<br/>版本链"]
        end
        
        subgraph "**时间戳服务**"
            style 时间戳服务 fill:#fce4ec,stroke:#880e4f,stroke-width:2px
            GTS["**GTS Service**<br/>全局时间戳"]
            SCN["**SCN Generator**<br/>系统变更号"]
        end
        
        subgraph "**日志服务**"
            style 日志服务 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
            REDO["**Redo Log**<br/>重做日志"]
            UNDO["**Undo Log**<br/>回滚日志"]
        end
    end
    
    CLI --> TXSVC
    TXSVC --> TXDESC
    TXDESC --> TXCTX
    TXCTX --> MVCC
    MVCC --> SNAPSHOT
    MVCC --> VERSION
    
    TXSVC --> GTS
    GTS --> SCN
    
    TXCTX --> REDO
    TXCTX --> UNDO
    
    style CLI fill:#90caf9,stroke:#1565c0,stroke-width:2px
    style TXSVC fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style TXDESC fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style TXCTX fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style MVCC fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style SNAPSHOT fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style VERSION fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style GTS fill:#f48fb1,stroke:#c2185b,stroke-width:2px
    style SCN fill:#f48fb1,stroke:#c2185b,stroke-width:2px
    style REDO fill:#fff59d,stroke:#f9a825,stroke-width:2px
    style UNDO fill:#fff59d,stroke:#f9a825,stroke-width:2px
```

---

## 2. 事务生命周期

### 2.1 事务状态机

```mermaid
stateDiagram-v2
    [*] --> **初始化**: BEGIN
    **初始化** --> **活跃**: 分配 TxID
    **活跃** --> **预提交**: COMMIT 请求
    **预提交** --> **已提交**: Redo Log 持久化
    **已提交** --> [*]: 释放资源
    
    **活跃** --> **回滚中**: ROLLBACK
    **回滚中** --> **已回滚**: 应用 Undo Log
    **已回滚** --> [*]: 释放资源
    
    **活跃** --> **回滚中**: 错误/冲突
    **预提交** --> **回滚中**: 提交失败
    
    note right of **活跃**
        **状态说明**:
        - 执行 SQL 语句
        - 生成 Undo Log
        - 写入 MemTable
        - 持有锁
    end note
    
    note right of **预提交**
        **状态说明**:
        - 写入 Redo Log
        - 等待日志持久化
        - 两阶段提交 (2PC)
    end note
```

### 2.2 事务执行时序图

```mermaid
sequenceDiagram
    participant **客户端**
    participant **SQL引擎**
    participant **事务服务**
    participant **GTS服务**
    participant **MVCC引擎**
    participant **日志服务**
    participant **存储引擎**
    
    rect rgb(230, 245, 255)
    Note over 客户端,存储引擎: **阶段 1: 事务开启**
    **客户端**->>**SQL引擎**: BEGIN
    **SQL引擎**->>**事务服务**: 1. 开启事务
    **事务服务**->>**事务服务**: 2. 分配 TxID
    **事务服务**->>**GTS服务**: 3. 获取开始时间戳 (start_scn)
    **GTS服务**-->>**事务服务**: 返回 start_scn
    **事务服务**->>**MVCC引擎**: 4. 创建快照 (Snapshot)
    **MVCC引擎**-->>**事务服务**: 快照就绪
    **事务服务**-->>**客户端**: 事务开启完成
    end
    
    rect rgb(255, 243, 224)
    Note over 客户端,存储引擎: **阶段 2: 执行 SQL 语句**
    **客户端**->>**SQL引擎**: INSERT/UPDATE/DELETE
    **SQL引擎**->>**事务服务**: 5. 执行写入操作
    **事务服务**->>**MVCC引擎**: 6. 检查写入冲突
    **MVCC引擎**-->>**事务服务**: 无冲突
    **事务服务**->>**存储引擎**: 7. 写入 MemTable (新版本)
    **存储引擎**-->>**事务服务**: 写入完成
    **事务服务**->>**事务服务**: 8. 生成 Undo Log
    **事务服务**-->>**客户端**: SQL 执行成功
    end
    
    rect rgb(232, 245, 233)
    Note over 客户端,存储引擎: **阶段 3: 事务提交**
    **客户端**->>**SQL引擎**: COMMIT
    **SQL引擎**->>**事务服务**: 9. 请求提交
    **事务服务**->>**GTS服务**: 10. 获取提交时间戳 (commit_scn)
    **GTS服务**-->>**事务服务**: 返回 commit_scn
    **事务服务**->>**日志服务**: 11. 写入 Redo Log
    **日志服务**->>**日志服务**: 12. 持久化到磁盘 (fsync)
    **日志服务**-->>**事务服务**: 日志持久化完成
    **事务服务**->>**MVCC引擎**: 13. 标记版本为已提交
    **MVCC引擎**-->>**事务服务**: 版本可见
    **事务服务**->>**事务服务**: 14. 释放锁
    **事务服务**-->>**客户端**: 提交成功
    end
```

---

## 3. MVCC (多版本并发控制)

### 3.1 MVCC 原理

**MVCC** 通过为每个事务创建数据快照，实现**读写不阻塞**、**写写冲突检测**的高并发控制。

**核心思想**：
- 每个事务看到的是数据的**快照版本**
- 写操作生成**新版本**，不覆盖旧版本
- 通过**时间戳 (SCN)** 判断版本可见性

### 3.2 版本链结构

每一行数据可能存在多个版本，通过链表连接：

```mermaid
graph LR
    subgraph "**Row Key: user_id=1**"
        style Row Key: user_id=1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
        
        HEAD["**最新版本**<br/>commit_scn=150<br/>name='Bob'<br/>age=30"]
        V1["**版本 1**<br/>commit_scn=100<br/>name='Alice'<br/>age=25"]
        V2["**版本 2**<br/>commit_scn=50<br/>name='Alice'<br/>age=20"]
    end
    
    HEAD -->|prev| V1
    V1 -->|prev| V2
    
    style HEAD fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style V1 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style V2 fill:#dcedc8,stroke:#2e7d32,stroke-width:2px
```

**版本链字段**：
- `trans_id`: 创建该版本的事务 ID
- `commit_scn`: 事务提交时间戳
- `data`: 实际数据内容
- `prev_version`: 指向前一个版本

### 3.3 快照隔离 (Snapshot Isolation)

**快照隔离** 是 SeekDB 默认的隔离级别，符合 **ANSI SQL 的 REPEATABLE READ**。

```mermaid
sequenceDiagram
    participant **事务A** as **事务 A (SCN=100)**
    participant **事务B** as **事务 B (SCN=150)**
    participant **MVCC引擎**
    participant **版本链**
    
    rect rgb(230, 245, 255)
    Note over 事务A,版本链: **事务 A 读取数据 (快照 SCN=100)**
    **事务A**->>**MVCC引擎**: 读取 user_id=1
    **MVCC引擎**->>**版本链**: 查找 commit_scn <= 100 的版本
    **版本链**-->>**MVCC引擎**: 返回版本 (commit_scn=50, name='Alice', age=20)
    **MVCC引擎**-->>**事务A**: 返回 Alice, 20
    end
    
    rect rgb(255, 243, 224)
    Note over 事务A,版本链: **事务 B 更新数据 (commit_scn=150)**
    **事务B**->>**MVCC引擎**: UPDATE user SET age=30 WHERE id=1
    **MVCC引擎**->>**版本链**: 插入新版本 (commit_scn=150, age=30)
    **版本链**-->>**MVCC引擎**: 新版本已写入
    **MVCC引擎**-->>**事务B**: UPDATE 成功
    end
    
    rect rgb(232, 245, 233)
    Note over 事务A,版本链: **事务 A 再次读取 (快照不变)**
    **事务A**->>**MVCC引擎**: 读取 user_id=1
    **MVCC引擎**->>**版本链**: 查找 commit_scn <= 100 的版本
    **版本链**-->>**MVCC引擎**: 返回版本 (commit_scn=50, age=20)
    **MVCC引擎**-->>**事务A**: 依然返回 Alice, 20 (可重复读)
    end
```

### 3.4 可见性判断算法

**伪代码**：
```cpp
bool is_visible(RowVersion* version, Transaction* tx) {
    // 1. 该版本是当前事务自己写的
    if (version->trans_id == tx->id) {
        return true;
    }
    
    // 2. 版本的提交时间戳 <= 当前事务的快照时间戳
    if (version->commit_scn > 0 && version->commit_scn <= tx->snapshot_scn) {
        return true;
    }
    
    // 3. 版本未提交或在快照之后提交
    return false;
}
```

**示例**：
| **版本** | **commit_scn** | **事务 A (snapshot_scn=100)** | **事务 B (snapshot_scn=200)** |
|---------|---------------|------------------------------|------------------------------|
| 版本 1 | 50 | ✅ 可见 | ✅ 可见 |
| 版本 2 | 100 | ✅ 可见 | ✅ 可见 |
| 版本 3 | 150 | ❌ 不可见 | ✅ 可见 |
| 版本 4 | 250 | ❌ 不可见 | ❌ 不可见 |

---

## 4. 时间戳服务 (GTS)

### 4.1 GTS 架构

**GTS (Global Timestamp Service)** 提供全局递增的时间戳，用于事务版本管理。

**代码位置**: `src/storage/tx/ob_gts_source.h`

```mermaid
graph TB
    subgraph "**GTS 服务架构**"
        style GTS 服务架构 fill:#fce4ec,stroke:#880e4f,stroke-width:3px
        
        subgraph "**时间戳生成**"
            style 时间戳生成 fill:#f8bbd0,stroke:#c2185b,stroke-width:2px
            GEN["**SCN Generator**<br/>单调递增生成器"]
            CLOCK["**物理时钟**<br/>(微秒级)"]
            COUNTER["**逻辑计数器**<br/>(同一微秒内递增)"]
        end
        
        subgraph "**本地缓存**"
            style 本地缓存 fill:#fce4ec,stroke:#c2185b,stroke-width:2px
            CACHE["**Local Cache**<br/>批量预分配"]
        end
        
        subgraph "**全局同步 (单机版简化)**"
            style 全局同步 fill:#ffebee,stroke:#c62828,stroke-width:2px
            SYNC["**Sync Service**<br/>(单机无需同步)"]
        end
    end
    
    GEN --> CLOCK
    GEN --> COUNTER
    GEN --> CACHE
    CACHE --> SYNC
    
    style GEN fill:#f48fb1,stroke:#c2185b,stroke-width:2px
    style CLOCK fill:#f8bbd0,stroke:#c2185b,stroke-width:2px
    style COUNTER fill:#f8bbd0,stroke:#c2185b,stroke-width:2px
    style CACHE fill:#f8bbd0,stroke:#c2185b,stroke-width:2px
    style SYNC fill:#ffcdd2,stroke:#c62828,stroke-width:2px
```

### 4.2 SCN 生成算法

**SCN (System Change Number)** 由两部分组成：

```
SCN = (物理时间戳 << 20) | 逻辑计数器
      ← 44 bits →          ← 20 bits →
```

- **物理时间戳**：微秒级精度 (44 bits，可表示约 557 年)
- **逻辑计数器**：同一微秒内递增 (20 bits，可表示 100 万个事务/微秒)

**生成流程**：
```mermaid
sequenceDiagram
    participant **事务**
    participant **GTS服务**
    participant **本地缓存**
    participant **时钟**
    
    **事务**->>**GTS服务**: 1. 请求时间戳
    **GTS服务**->>**本地缓存**: 2. 从缓存分配
    alt 缓存有剩余
        **本地缓存**-->>**GTS服务**: 返回 SCN
    else 缓存耗尽
        **GTS服务**->>**时钟**: 3. 读取当前时间 (μs)
        **时钟**-->>**GTS服务**: 返回时间戳
        **GTS服务**->>**GTS服务**: 4. 生成新批次 SCN<br/>(时间戳 << 20 + 计数器)
        **GTS服务**->>**本地缓存**: 5. 更新缓存
        **本地缓存**-->>**GTS服务**: 返回 SCN
    end
    **GTS服务**-->>**事务**: 返回 SCN
```

---

## 5. 锁机制

### 5.1 锁类型

SeekDB 支持多种锁类型，用于不同的并发控制场景：

| **锁类型** | **粒度** | **用途** | **冲突规则** |
|----------|---------|---------|------------|
| **Row Lock** | 行级 | 写操作锁定行 | 写写冲突，读写不冲突 |
| **Table Lock** | 表级 | DDL 操作 | 排他锁阻塞所有操作 |
| **Tablet Lock** | 分片级 | 数据迁移 | 锁定整个分片 |

### 5.2 锁冲突矩阵

|  | **S (共享锁)** | **X (排他锁)** |
|---|--------------|--------------|
| **S** | ✅ 兼容 | ❌ 冲突 |
| **X** | ❌ 冲突 | ❌ 冲突 |

### 5.3 死锁检测

```mermaid
graph TB
    subgraph "**死锁检测流程**"
        style 死锁检测流程 fill:#fff3e0,stroke:#e65100,stroke-width:3px
        A["**事务等待锁**"]
        B["**构建等待图**<br/>(Wait-For Graph)"]
        C["**检测环路**"]
        D["**选择牺牲者**<br/>(优先级最低)"]
        E["**回滚事务**"]
        F["**释放锁资源**"]
    end
    
    A --> B
    B --> C
    C -->|发现死锁| D
    C -->|无死锁| A
    D --> E
    E --> F
    
    style A fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style B fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style C fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style D fill:#ffab91,stroke:#d84315,stroke-width:2px
    style E fill:#ffab91,stroke:#d84315,stroke-width:2px
    style F fill:#ffab91,stroke:#d84315,stroke-width:2px
```

**等待图示例**：
```mermaid
graph LR
    TX1["**事务 1**"]
    TX2["**事务 2**"]
    TX3["**事务 3**"]
    
    TX1 -->|等待| TX2
    TX2 -->|等待| TX3
    TX3 -->|等待| TX1
    
    style TX1 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style TX2 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style TX3 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
```
**结果**：检测到环路（死锁），回滚优先级最低的事务。

---

## 6. 两阶段提交 (2PC)

### 6.1 2PC 流程

SeekDB 单机版简化了 2PC 流程（分布式版需要完整 2PC）：

```mermaid
sequenceDiagram
    participant **协调者** as **事务协调者**
    participant **参与者1** as **LS 1 (日志流)**
    participant **参与者2** as **LS 2 (日志流)**
    
    rect rgb(230, 245, 255)
    Note over 协调者,参与者2: **阶段 1: Prepare (准备)**
    **协调者**->>**参与者1**: 1. 发送 PREPARE 消息
    **参与者1**->>**参与者1**: 2. 检查约束、锁资源
    **参与者1**->>**参与者1**: 3. 写入 Redo Log
    **参与者1**-->>**协调者**: 4. 回复 YES
    
    **协调者**->>**参与者2**: 5. 发送 PREPARE 消息
    **参与者2**->>**参与者2**: 6. 检查约束、锁资源
    **参与者2**->>**参与者2**: 7. 写入 Redo Log
    **参与者2**-->>**协调者**: 8. 回复 YES
    end
    
    rect rgb(232, 245, 233)
    Note over 协调者,参与者2: **阶段 2: Commit (提交)**
    **协调者**->>**协调者**: 9. 所有参与者都 YES
    **协调者**->>**参与者1**: 10. 发送 COMMIT 消息
    **参与者1**->>**参与者1**: 11. 标记版本为已提交
    **参与者1**->>**参与者1**: 12. 释放锁
    **参与者1**-->>**协调者**: 13. 回复 ACK
    
    **协调者**->>**参与者2**: 14. 发送 COMMIT 消息
    **参与者2**->>**参与者2**: 15. 标记版本为已提交
    **参与者2**->>**参与者2**: 16. 释放锁
    **参与者2**-->>**协调者**: 17. 回复 ACK
    
    **协调者**->>**协调者**: 18. 事务提交完成
    end
```

### 6.2 单机版简化

SeekDB 单机版只有**一个日志流 (LS)**，2PC 退化为：

1. **写入 Redo Log** → 持久化
2. **标记事务为已提交** → MVCC 版本可见
3. **释放锁** → 其他事务可访问

---

## 7. 事务优化技术

### 7.1 批量提交 (Group Commit)

多个事务的 Redo Log 批量写入磁盘，减少 fsync 次数：

```mermaid
graph LR
    subgraph "**Group Commit**"
        style Group Commit fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
        TX1["**事务 1**"]
        TX2["**事务 2**"]
        TX3["**事务 3**"]
        BATCH["**批量 Log Buffer**"]
        DISK["**一次 fsync**"]
    end
    
    TX1 --> BATCH
    TX2 --> BATCH
    TX3 --> BATCH
    BATCH --> DISK
    
    style TX1 fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style TX2 fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style TX3 fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
    style BATCH fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style DISK fill:#dcedc8,stroke:#2e7d32,stroke-width:2px
```

**性能提升**：
- 单事务提交：1000 TPS (每次 fsync 1ms)
- 批量提交 (10 个事务/批)：10000 TPS

### 7.2 并行提交 (Parallel Commit)

多个参与者并行执行 PREPARE 和 COMMIT：

```mermaid
gantt
    title **并行提交时序**
    dateFormat X
    axisFormat %L
    
    section **事务 A**
    Prepare :a1, 0, 10
    Commit  :a2, 10, 5
    
    section **事务 B**
    Prepare :b1, 0, 10
    Commit  :b2, 10, 5
    
    section **事务 C**
    Prepare :c1, 0, 10
    Commit  :c2, 10, 5
```

### 7.3 乐观锁优化 (OCC)

**乐观并发控制 (Optimistic Concurrency Control)**：

- **假设无冲突**：事务执行过程中不加锁
- **提交时验证**：检查是否有写写冲突
- **冲突重试**：发现冲突后回滚并重试

**适用场景**：读多写少、冲突概率低

---

## 8. Undo Log 与回滚

### 8.1 Undo Log 结构

**Undo Log** 记录事务修改前的数据，用于回滚和 MVCC 读取旧版本。

```mermaid
graph TB
    subgraph "**Undo Log 链**"
        style Undo Log 链 fill:#fff3e0,stroke:#e65100,stroke-width:3px
        HEAD["**当前版本**<br/>age=30"]
        UNDO1["**Undo Log 1**<br/>age=25 (修改前)"]
        UNDO2["**Undo Log 2**<br/>age=20 (修改前)"]
    end
    
    HEAD -->|prev| UNDO1
    UNDO1 -->|prev| UNDO2
    
    style HEAD fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style UNDO1 fill:#ffab91,stroke:#e65100,stroke-width:2px
    style UNDO2 fill:#ff8a65,stroke:#e65100,stroke-width:2px
```

### 8.2 回滚流程

```mermaid
sequenceDiagram
    participant **事务**
    participant **事务服务**
    participant **Undo Log**
    participant **MemTable**
    
    **事务**->>**事务服务**: ROLLBACK
    **事务服务**->>**Undo Log**: 1. 读取 Undo Log 链
    loop 遍历 Undo Log
        **Undo Log**-->>**事务服务**: 返回修改前的值
        **事务服务**->>**MemTable**: 2. 恢复到修改前的版本
    end
    **事务服务**->>**事务服务**: 3. 释放锁
    **事务服务**-->>**事务**: 回滚完成
```

---

## 9. 隔离级别

### 9.1 支持的隔离级别

| **隔离级别** | **脏读** | **不可重复读** | **幻读** | **实现方式** |
|------------|---------|-------------|---------|------------|
| **READ UNCOMMITTED** | ✅ 可能 | ✅ 可能 | ✅ 可能 | 不使用 MVCC |
| **READ COMMITTED** | ❌ 不会 | ✅ 可能 | ✅ 可能 | 每条 SQL 新快照 |
| **REPEATABLE READ** (默认) | ❌ 不会 | ❌ 不会 | ✅ 可能 | 事务级快照 |
| **SERIALIZABLE** | ❌ 不会 | ❌ 不会 | ❌ 不会 | 严格两阶段锁 |

### 9.2 隔离级别示例

**REPEATABLE READ (可重复读)**：

| **时间** | **事务 A** | **事务 B** | **说明** |
|---------|-----------|-----------|---------|
| T1 | BEGIN (snapshot_scn=100) |  | 事务 A 开启 |
| T2 | SELECT age FROM user WHERE id=1 → 20 |  | 读取快照版本 |
| T3 |  | BEGIN (snapshot_scn=150) | 事务 B 开启 |
| T4 |  | UPDATE user SET age=30 WHERE id=1 | 事务 B 修改 |
| T5 |  | COMMIT (commit_scn=200) | 事务 B 提交 |
| T6 | SELECT age FROM user WHERE id=1 → 20 |  | 依然读到 20（可重复读） |
| T7 | COMMIT |  | 事务 A 提交 |

---

## 10. 性能数据

### 10.1 事务吞吐量

| **场景** | **隔离级别** | **TPS** | **平均延迟** |
|---------|------------|---------|------------|
| 只读事务 | REPEATABLE READ | 100,000+ | <1 ms |
| 简单写入 | REPEATABLE READ | 50,000+ | 2-5 ms |
| 复杂写入（含索引） | REPEATABLE READ | 10,000+ | 10-20 ms |

### 10.2 MVCC 开销

- **版本链长度**：平均 3-5 个版本/行
- **版本清理**：后台线程定期清理过期版本
- **读放大**：平均扫描 1.2 个版本（大多数情况读最新版本）

---

## 11. 总结

### 11.1 关键技术

| **技术** | **实现** | **优势** |
|---------|---------|---------|
| **MVCC** | 版本链 + SCN | 读写不阻塞，高并发 |
| **快照隔离** | 事务级快照 | 可重复读，无幻读 |
| **GTS** | 物理时钟 + 逻辑计数器 | 单调递增，高性能 |
| **Group Commit** | 批量 fsync | 减少磁盘 IO |
| **死锁检测** | Wait-For Graph | 快速发现和解决死锁 |

### 11.2 代码位置

| **模块** | **目录** |
|---------|---------|
| 事务服务 | `src/storage/tx/ob_trans_service.h` |
| MVCC 引擎 | `src/storage/memtable/mvcc/` |
| GTS 服务 | `src/storage/tx/ob_gts_source.h` |
| 锁管理 | `src/storage/tablelock/` |

---

## 12. 下一章导航

- ⬅️ 上一章：[核心模块详解](02_核心模块详解.md)
- ➡️ 下一章：[Redo 与崩溃恢复](04_Redo与崩溃恢复.md)

---

**文档版本**: v1.0  
**更新日期**: 2025-11-24  
**维护团队**: OceanBase SeekDB Team

