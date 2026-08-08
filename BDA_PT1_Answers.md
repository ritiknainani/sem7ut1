# Big Data Analytics (BDA) - PT-1 Preparation Guide
## Mumbai University (MU) - Sem 7, Computer Engineering
**College**: Thadomal Shahani Engineering College (TSEC)
**Modules**: 1, 2, and 3

---

## Part A: Question Bank Analysis & Past Trends

### Exam Format Analysis (PT/Class Test)
- **Total Marks**: 20
- **Duration**: 1 Hour
- **Standard Pattern**: 
  - Q1: Compulsory (usually 5-10 marks, combinations of short notes or differences)
  - Q2 & Q3: Attempt any 1 (usually 10-15 marks, encompassing long answers or MapReduce numericals)

### Priority Classification based on MU Trends

| Priority | Question Pattern / Topic | Questions |
| :---: | :--- | :--- |
| 🔴 **HIGHEST** | MapReduce Numericals & Relational Algebra, Matrix Multiplication | Q18, Q20, Q21, Q22, Q23 |
| 🟠 **HIGH** | Core Architecture & Concepts (HDFS, MapReduce Pipeline, CAP Theorem) | Q4, Q13, Q16, Q17, Q24 |
| 🟡 **MEDIUM** | Differences and Characteristics (3Vs/5Vs, RDBMS vs NoSQL, Name/Data node) | Q1, Q2, Q3, Q10, Q11, Q12, Q25, Q27 |
| 🟢 **STANDARD** | Ecosystem components, business drivers, NoSQL types | Q5, Q6, Q7, Q8, Q9, Q14, Q15, Q19, Q26, Q28, Q29, Q30, Q31 |

### Question Patterns
- **Numerical / Pseudo Code**: Matrix multiplications, Relational algebra MapReduce operations.
- **Theory + Example**: 3Vs/5Vs with social media, CAP theorem with examples, NoSQL patterns.
- **Compare/Contrast**: RDBMS vs Hadoop, Name Node vs Data Node, RDBMS vs NoSQL.
- **Short Notes**: Hadoop Ecosystem, CAP Theorem, Key-Value stores.

---

## Part B: Complete Answers

### Module 1: Introduction to Big Data and Hadoop

#### Q1) Describe Any 5 characteristics of Big Data (Dec 2017)
**Definition**: Big Data refers to data sets that are too large or complex to be dealt with by traditional data-processing application software.

**The 5 Vs (Characteristics):**
1. **Volume**: The sheer amount of data generated every second. E.g., Petabytes or Exabytes of data.
2. **Velocity**: The speed at which data is generated, processed, and analyzed. E.g., real-time streaming data.
3. **Variety**: The different formats of data (Structured, Semi-structured, Unstructured). E.g., text, images, videos, logs.
4. **Veracity**: The trustworthiness or quality of the data. Big data often contains noise and abnormalities.
5. **Value**: The usefulness of the data in decision-making and extracting insights.

#### Q2) Mention 4 characteristics of Big Data. Elaborate these characteristics with respect to social media website (May 2023)
**Characteristics w.r.t Social Media (e.g., Facebook, Twitter):**
1. **Volume**: Social media generates terabytes of data daily (posts, images, videos).
2. **Velocity**: Millions of tweets and posts are uploaded per minute (real-time data generation).
3. **Variety**: Data includes unstructured text (comments), multimedia (photos, videos), and structured data (user profiles).
4. **Veracity**: Spam accounts, fake news, and bots reduce the reliability of social media data.

#### Q3) Distinguish between Name node and Data Node (May 2023)
| Feature | Name Node (Master) | Data Node (Slave) |
| :--- | :--- | :--- |
| **Role** | Master node that manages the filesystem namespace. | Slave node that stores the actual data. |
| **Storage** | Stores metadata (file-to-block mapping). | Stores the actual blocks of files. |
| **Failure** | Single point of failure (unless High Availability is set up). | Fault-tolerant (data is replicated across multiple nodes). |
| **Hardware** | Requires high RAM and processing power. | Requires high storage capacity. |
| **Function** | Regulates client access and handles block assignments. | Performs read/write operations upon request. |

#### Q4) Explain Physical Architecture of Hadoop (Dec 2019)
**Definition**: Hadoop operates on a Master-Slave physical architecture where processing and storage are distributed.

**Architecture Details:**
1. **Master Nodes**: Contains the NameNode (for HDFS) and ResourceManager (for YARN).
2. **Slave Nodes (Worker Nodes)**: Contains DataNodes (for HDFS) and NodeManagers (for YARN).
3. **Client Node**: Submits jobs and interacts with the cluster.
4. **Network**: Typically configured in racks, where intra-rack communication is faster than inter-rack communication.

```mermaid
graph TD
    Client[Client Node] --> |Submits Job| Master
    Master[Master Node: NameNode + ResourceManager]
    Master --> |Manages| Slave1
    Master --> |Manages| Slave2
    Master --> |Manages| Slave3
    Slave1[Worker Node 1: DataNode + NodeManager]
    Slave2[Worker Node 2: DataNode + NodeManager]
    Slave3[Worker Node 3: DataNode + NodeManager]
```

#### Q5) Explain Hadoop Ecosystem with core components
**Core Components:**
1. **HDFS**: Distributed storage system.
2. **YARN**: Resource management and job scheduling (Yet Another Resource Negotiator).
3. **MapReduce**: Distributed data processing framework.
4. **Pig**: Scripting language for data flow (Pig Latin).
5. **Hive**: SQL-like querying for HDFS data (HiveQL).
6. **HBase**: NoSQL columnar database on top of HDFS.
7. **Sqoop / Flume**: Data ingestion tools (Sqoop for structured, Flume for unstructured streaming data).
8. **ZooKeeper**: Distributed coordination service.

#### Q6) How big data problems are handled by hadoop ecosystem
- **Volume Problem**: Handled by **HDFS** which scales horizontally by adding more commodity hardware (DataNodes).
- **Processing Problem**: Handled by **MapReduce/YARN** which brings computation to the data (data locality) instead of moving data.
- **Variety Problem**: Hadoop can store structured, semi-structured, and unstructured data without a pre-defined schema.
- **Cost Problem**: Built on inexpensive, commodity hardware instead of costly enterprise servers.

#### Q7) Explain Limitations of Hadoop Ecosystem
1. **Not for Real-Time Processing**: MapReduce is designed for batch processing, not real-time or low-latency analytics.
2. **Small Files Problem**: NameNode stores metadata in RAM; too many small files exhaust RAM quickly.
3. **Complexity**: Steep learning curve and difficult cluster management.
4. **Security**: Missing native robust security and encryption standards out of the box (requires Kerberos setup).
5. **Vulnerability**: NameNode can be a single point of failure (without HA configuration).

#### Q8) Explain How Hadoop goals are covered in the Hadoop distributed file system.
*See Q19 for detailed answer.*

#### Q9) How big data problems are handled by Hadoop system. (May 2019)
*See Q6 for the answer.*

#### Q10) Compare Big data analytics with traditional data mining and warehousing (Dec 2018)
| Feature | Traditional Data Warehousing/Mining | Big Data Analytics |
| :--- | :--- | :--- |
| **Data Types** | Structured (Relational data). | Structured, Semi-structured, Unstructured. |
| **Schema** | Schema-on-write (pre-defined). | Schema-on-read (flexible). |
| **Hardware** | Expensive, specialized enterprise servers. | Inexpensive, distributed commodity hardware. |
| **Processing** | Complex ETL, localized processing. | Distributed processing, bring computation to data. |
| **Volume limit** | Terabytes. | Petabytes and Exabytes. |

#### Q11) Difference between traditional RDBMS and Hadoop (Dec 2023)
| Feature | RDBMS | Hadoop |
| :--- | :--- | :--- |
| **Data Format** | Structured data only. | Structured, semi-structured, unstructured. |
| **Processing** | OLTP and OLAP. | Primarily batch processing. |
| **Scaling** | Vertical scaling (Scale-up). | Horizontal scaling (Scale-out). |
| **Integrity** | ACID properties strictly followed. | Eventual consistency, no strict ACID. |
| **Cost** | High (Commercial licenses & hardware). | Low (Open-source, commodity hardware). |

#### Q12) What are the 3 Vs of Big Data? Give 2 big data case studies indicating respective Vs with justification. (Dec 2023)
**The 3 Vs**: Volume (Size), Velocity (Speed), Variety (Data Types).

**Case Study 1: E-commerce (Amazon/Flipkart)**
- **Volume**: Millions of user transactions and product listings.
- **Velocity**: Real-time clickstream data and dynamic pricing updates.
- **Variety**: Product images, user reviews (text), transaction records (structured).

**Case Study 2: Healthcare & Wearables**
- **Volume**: Petabytes of MRI scans and genomic data.
- **Velocity**: Continuous heart rate and vital streams from IoT devices.
- **Variety**: Scans (images), doctor notes (text), sensor data (time-series).

### Module 2: Hadoop HDFS and MapReduce

#### Q13) Explain Concept of MapReduce with an example (Dec 2019)
**Definition**: MapReduce is a programming model for parallel and distributed processing of large datasets.

**Concept**:
1. **Map Phase**: Filters and transforms input data into intermediate Key-Value pairs.
2. **Shuffle/Sort Phase**: Groups all values associated with the same key.
3. **Reduce Phase**: Aggregates the grouped values to produce the final output.

**Example: Word Count**
- **Input**: "Hello World Hello Hadoop"
- **Map Output**: `(Hello, 1), (World, 1), (Hello, 1), (Hadoop, 1)`
- **Shuffle Output**: `(Hello, [1, 1]), (World, [1]), (Hadoop, [1])`
- **Reduce Output**: `(Hello, 2), (World, 1), (Hadoop, 1)`

#### Q14) What is MapReduce? Explain role of combiner with example (Dec 2019)
**Definition**: See Q13.

**Role of Combiner (Mini-Reducer)**:
- Operates on the output of the Mapper *before* it is sent over the network to the Reducer.
- Performs local aggregation to reduce network traffic and shuffling overhead.

**Example**:
- Mapper Output (Node 1): `(Car, 1), (Car, 1), (Bike, 1)`
- Without Combiner: All 3 pairs are sent over the network.
- **With Combiner**: Output is grouped locally to `(Car, 2), (Bike, 1)`, saving bandwidth before sending to the main Reducer.

#### Q15) Explain how node failure is handled in Hadoop (Dec 2023)
**Node Failure Handling Mechanism:**
1. **Heartbeat Signals**: DataNodes send periodic heartbeats (e.g., every 3 seconds) to the NameNode.
2. **Timeout**: If NameNode doesn't receive a heartbeat for a specific time (e.g., 10 minutes), the node is marked as "Dead".
3. **Re-replication**: The NameNode determines which blocks were on the failed node.
4. **Recovery**: NameNode instructs active DataNodes holding replicas of those blocks to copy them to other active nodes to maintain the replication factor (default 3).

#### Q16) Explain Architecture HDFS in detail
**Definition**: HDFS (Hadoop Distributed File System) stores large files across multiple machines.

**Architecture Components:**
1. **NameNode**: Master server. Stores namespace, directory tree, metadata, and block mapping in RAM.
2. **DataNode**: Worker nodes. Store the actual data blocks (default block size 128MB). Serves read/write requests.
3. **Secondary NameNode**: Not a backup NameNode. It merges the FSImage and EditLogs periodically to prevent EditLogs from growing too large.

```mermaid
graph TD
    Client[HDFS Client] -->|Read/Write Request| NN[NameNode]
    NN -->|Metadata/Block Locations| Client
    Client -->|Direct Data Transfer| DN1[DataNode 1]
    Client -->|Direct Data Transfer| DN2[DataNode 2]
    DN1 -->|Replication| DN3[DataNode 3]
```

#### Q17) Explain Map Reduce execution pipeline with suitable example (Dec 2023)
**Execution Pipeline:**
1. **Input Splits**: Input file is divided into splits.
2. **Record Reader**: Converts splits into Key-Value pairs.
3. **Map Phase**: User-defined mapper processes pairs to generate intermediate pairs.
4. **Combiner (Optional)**: Local aggregation.
5. **Partitioner**: Determines which reducer gets which key.
6. **Shuffle & Sort**: Framework groups and sorts intermediate pairs by key.
7. **Reduce Phase**: User-defined reducer aggregates values per key.
8. **Output Format**: Final output written to HDFS.

*(Use the Word Count example from Q13 as the suitable example)*

#### Q18) Write Pseudo Code for Matrix vector multiplication by Map Reduce with example. (Dec 2019 / May 2019)
**Matrix (M) x Vector (V)**
Let M be a matrix of size *n x m* and V be a vector of size *m x 1*.

**Map Phase:**
```python
# Mapper input: Key=RowID(i), Value=RowElements(M[i][j])
# Vector V is available in memory to all Mappers
def mapper(key, value):
    row_index = key
    row_elements = value.split(',') # M[i][0], M[i][1], ...
    sum = 0
    for j in range(len(row_elements)):
        sum += float(row_elements[j]) * V[j]
    emit(row_index, sum)
```

**Reduce Phase:**
```python
# Reducer input: Key=RowID, Values=[sum]
def reducer(key, values):
    emit(key, values[0]) # Since sum is fully calculated in mapper
```

#### Q19) Explain how Hadoop goals are covered in hadoop distributed file system (May 2019)
**HDFS Goals and Coverage:**
1. **Fault Tolerance**: Achieved through data replication across multiple DataNodes (default 3).
2. **Large Datasets**: Achieved by splitting files into large blocks (128MB) and storing them across clusters.
3. **Data Locality**: Moving computation to the data. HDFS exposes block locations so MapReduce tasks can run on the node holding the data.
4. **High Throughput**: Streaming access pattern ensures high bandwidth.
5. **Hardware Portability**: Built on Java, runs on commodity hardware.

#### Q20) Write pseudo code for mapper() function and reducer() function for the following relational operations:

1. **Selection (σ_c(R))**:
```python
def mapper(key, value):
    # value represents a tuple in R
    if satisfies_condition(value, C):
        emit(value, value)

def reducer(key, values):
    emit(key, key) # Output distinct tuples
```

2. **Projection (π_A(R))**:
```python
def mapper(key, value):
    projected_tuple = extract_attributes(value, A)
    emit(projected_tuple, projected_tuple)

def reducer(key, values):
    # Emits only once per key to remove duplicates
    emit(key, key)
```

3. **Intersection (R ∩ S)**:
```python
def mapper(key, value):
    emit(value, value) # Emit tuple as key and value

def reducer(key, values):
    count = 0
    for v in values:
        count += 1
    # Tuple must exist in both R and S
    if count == 2:
        emit(key, key)
```

4. **Union (R ∪ S)**:
```python
def mapper(key, value):
    emit(value, value)

def reducer(key, values):
    emit(key, key) # Emitting just once eliminates duplicates
```

5. **Minus (Difference R - S)**:
```python
def mapper(key, value, relation_name):
    # Emit tuple as key, and relation name as value
    emit(value, relation_name)

def reducer(key, values):
    in_R = False
    in_S = False
    for rel in values:
        if rel == 'R': in_R = True
        if rel == 'S': in_S = True
    
    if in_R and not in_S:
        emit(key, key)
```

#### Q21) Explain Natural Join and grouping and aggregation relational algebra operations using map reduce. (May 2023)

**1. Natural Join (R ⨝ S) on attribute B:**
```python
# R(A, B) and S(B, C)
def mapper(key, value, relation):
    if relation == 'R':
        # value is tuple (a, b)
        emit(b, ('R', a))
    else:
        # value is tuple (b, c)
        emit(b, ('S', c))

def reducer(key, values):
    # key is 'b'
    list_R = []
    list_S = []
    for val in values:
        if val[0] == 'R': list_R.append(val[1])
        if val[0] == 'S': list_S.append(val[1])
    
    # Cartesian product of matched tuples
    for r in list_R:
        for s in list_S:
            emit(key, (r, key, s)) # Emits (a, b, c)
```

**2. Grouping and Aggregation (γ_A, SUM(B) (R)):**
```python
def mapper(key, value):
    # Extract grouping attribute A and aggregation attribute B
    emit(value.A, value.B)

def reducer(key, values):
    total = 0
    for v in values:
        total += v
    emit(key, total)
```

#### Q22) Write a map reduce pseudo code to multiply two matrices. Apply map reduce working to perform M x V.
**M = [[1,2,6], [3,4,5]] (2x3), V = [7, 3, 4] (3x1)**

**Pseudo Code:** (See Q18 for logic)

**Step-by-step Working:**
- Matrix M: R0 = [1,2,6], R1 = [3,4,5]
- Vector V: [7, 3, 4] (In memory of all mappers)

**Mapper Input:**
- Split 1: `(0, "1,2,6")`
- Split 2: `(1, "3,4,5")`

**Mapper Execution:**
- **For Split 1**: 
  - `sum = (1*7) + (2*3) + (6*4) = 7 + 6 + 24 = 37`
  - `Emit: (0, 37)`
- **For Split 2**:
  - `sum = (3*7) + (4*3) + (5*4) = 21 + 12 + 20 = 53`
  - `Emit: (1, 53)`

**Shuffle & Sort / Reducer Input:**
- `(0, [37])`
- `(1, [53])`

**Reducer Output:**
- `(0, 37)`
- `(1, 53)`

**Final Result Vector:** `[37, 53]^T`

#### Q23) Apply map reduce working to perform following matrix multiplication:
**M = [[-1,2,5], [3,4,6]] × V = [1, 2, 3]** (Dec 2023)

**Mapper Input:**
- R0: `(0, "-1,2,5")`
- R1: `(1, "3,4,6")`
- Vector V: `[1, 2, 3]`

**Mapper Execution:**
- **R0**: `sum = (-1*1) + (2*2) + (5*3) = -1 + 4 + 15 = 18` -> `Emit (0, 18)`
- **R1**: `sum = (3*1) + (4*2) + (6*3) = 3 + 8 + 18 = 29` -> `Emit (1, 29)`

**Reducer Input & Output:**
- Reducer gets `(0, [18])`, outputs `(0, 18)`
- Reducer gets `(1, [29])`, outputs `(1, 29)`

**Final Answer:** `[18, 29]^T`

### Module 3: NoSQL

#### Q24) Explain CAP theorem. How is CAP different from ACID property in databases? (Dec 2019)
**Definition**: CAP Theorem (Brewer's Theorem) states that a distributed system can deliver at most two out of three characteristics: Consistency, Availability, and Partition Tolerance.

- **Consistency (C)**: Every read receives the most recent write or an error.
- **Availability (A)**: Every request receives a non-error response (but no guarantee it contains the most recent write).
- **Partition Tolerance (P)**: System continues to operate despite arbitrary network failures/partitions.

```mermaid
graph TD
    CAP[CAP Theorem Triangle]
    C[Consistency] --- A[Availability]
    A --- P[Partition Tolerance]
    P --- C
    C -.-> |CA: RDBMS| A
    C -.-> |CP: MongoDB, HBase| P
    A -.-> |AP: Cassandra, DynamoDB| P
```

**Difference from ACID:**
- **ACID (Atomicity, Consistency, Isolation, Durability)** focuses on transaction reliability and data integrity within a traditional RDBMS.
- **CAP** focuses on distributed system architecture choices regarding data availability and synchronization across network partitions.

#### Q25) What are the business drivers for NoSQL? Explain in detail any two NoSQL data store with suitable examples. (Dec 2019)
**Business Drivers:** See Q26.

**Two NoSQL Data Stores:**
1. **Document Store (e.g., MongoDB)**:
   - Stores data as semi-structured JSON-like documents.
   - Example: A user profile where fields can vary (User 1 has `age`, User 2 has `hobbies`).
   - Use-case: Content Management Systems, E-commerce catalogs.
2. **Key-Value Store (e.g., Redis, DynamoDB)**:
   - Simplest model; data is stored as a collection of Key-Value pairs.
   - Example: Caching user session `(SessionID_123: "{user: 'Ritik', login_time: '10:00'}")`.
   - Use-case: Session management, shopping carts, fast caching.

#### Q26) List and Explain the core business drivers behind the NoSQL movement. (May 2023)
1. **Massive Volume of Data**: Relational databases struggle to scale-up beyond a certain point. NoSQL allows easy scale-out horizontally.
2. **Data Variety (Schema-less)**: Need to store unstructured and semi-structured data (social media, IoT logs) without rigid schemas.
3. **Agile Development**: Developers need to adapt data structures quickly without running expensive database migrations.
4. **Cloud Computing**: Cloud architecture thrives on distributed, horizontally scalable commodity servers, aligning perfectly with NoSQL architecture.
5. **High Availability**: Applications require 24/7 uptime globally, needing databases that provide Partition Tolerance and Availability (AP systems).

#### Q27) What are the different architectural patterns in NoSQL? Explain Graph data store and Column Family store patterns with relevant examples. (May 2019)
**Architectural Patterns:**
1. Key-Value Store
2. Document Store
3. Column-Family Store
4. Graph Store

**Graph Data Store:**
- Consists of **Nodes** (entities) and **Edges** (relationships).
- Focuses heavily on the relationships between data points.
- **Example**: Neo4j. Used for social networks (User A *is friends with* User B), recommendation engines.

**Column-Family Store:**
- Data is stored in columns instead of rows. Highly optimized for read-heavy analytical queries on subsets of columns.
- Consists of a Row Key, Column Family, and Columns.
- **Example**: Apache Cassandra, HBase. Used for IoT telemetry, time-series data, and logging.

#### Q28) Differentiate between an RDBMS and a No-SQL Database (Dec 2019)
| Feature | RDBMS | NoSQL |
| :--- | :--- | :--- |
| **Data Model** | Tables with rows and columns (Relational). | Key-value, Document, Graph, Column-family. |
| **Schema** | Rigid and fixed predefined schema. | Dynamic/Schema-less. |
| **Scaling** | Vertical scaling. | Horizontal scaling. |
| **Transactions** | Strong ACID compliance. | BASE properties (Eventual consistency). |
| **Use cases** | Financial systems, ERP. | Big data, real-time web apps, caching. |

#### Q29) Describe characteristics of a NoSQL database (Dec 2017)
1. **Schema-Agnostic**: Flexible data model; fields can be added on the fly.
2. **Distributed & Horizontally Scalable**: Scales by adding more servers to the cluster.
3. **High Performance**: Optimized for specific data access patterns (e.g., fast read/writes).
4. **BASE Properties**: 
   - **B**asically **A**vailable
   - **S**oft state
   - **E**ventual consistency (favors availability over immediate consistency).
5. **API-driven**: Often uses RESTful APIs or specialized query languages instead of standard SQL.

#### Q30) Describe the four ways by which big data problems are handled by NOSQL (Dec 2023)
1. **Scalability (Volume)**: By utilizing a distributed cluster of commodity servers and auto-sharding data horizontally.
2. **Flexibility (Variety)**: By using schema-less data structures (JSON documents, Key-Values) capable of absorbing diverse data types.
3. **High Availability (Velocity/Streaming)**: By prioritizing Partition Tolerance and Availability (CAP theorem), ensuring continuous data ingestion without downtime.
4. **Performance Optimization**: By aligning the database type (Document, Graph, Wide-column) exactly with the specific application access pattern, preventing complex JOINs.

#### Q31) What is a key-value store? What are the benefits of using key-value store? (May 2023)
**Definition**: A NoSQL database that uses a simple hash table (dictionary) method to store and retrieve data. Data is represented as a unique key linked to a specific value.

**Benefits:**
1. **Extreme Speed**: O(1) time complexity for data retrieval since it relies on direct key lookup.
2. **High Scalability**: Extremely easy to partition and shard across distributed servers.
3. **Simplicity**: No complex queries or relations to manage.
4. **Caching Capability**: Often stores data completely in RAM (like Redis/Memcached) for ultra-fast session management and caching.

---

## Part C: Quick Revision Cheat Sheet

### One-Liners
- **Big Data**: Data too large/fast/varied for standard DBs. (3Vs: Volume, Velocity, Variety).
- **HDFS**: Hadoop's storage engine. Master = NameNode, Slave = DataNode.
- **MapReduce**: Hadoop's processing engine. Move compute to data. Map -> Shuffle -> Reduce.
- **YARN**: Resource Manager for Hadoop (Resource Negotiator).
- **NoSQL**: "Not Only SQL" - non-tabular, distributed databases for large-scale apps.
- **CAP Theorem**: Consistency, Availability, Partition Tolerance (Pick 2).
- **BASE**: Basically Available, Soft state, Eventual consistency (NoSQL's answer to ACID).

### Common MapReduce Phases
1. **Record Reader**: Byte stream to K-V pairs.
2. **Mapper**: Transforms data.
3. **Combiner**: Local mini-reducer (saves bandwidth).
4. **Partitioner**: Decides which reducer gets the data.
5. **Reducer**: Final aggregation.

### Key Formulas & Logic
- **MapReduce Matrix Multiplication**: Mapper computes dot product elements `M[i][j] * V[j]`, Reducer just outputs the sum. 
- **Relational Algebra in MapReduce**: 
  - *Selection/Projection*: Filter/extract in Map, emit distinct in Reduce.
  - *Join*: Tag tuples with table name in Map, cross-product matched tags in Reduce.

> [!WARNING] 
> **Exam Tip:** For Matrix Multiplication numericals, always explicitly state the Mapper Output Key-Value pairs and the Reducer Input Key-Value pairs to secure full marks.

> [!IMPORTANT]
> **Exam Tip:** Whenever explaining a NoSQL database type, draw a small diagram (e.g., a sample JSON for Document, or a node-edge graph for Graph DB) and list 2 real-world use cases.
