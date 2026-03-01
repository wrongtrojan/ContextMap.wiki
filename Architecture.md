## 资产管理

### 单一资产管理:

1. asset_id 资产的名字
2. asset_type 资产的类别(pdf/video)
3. asset_status 资产的状态 (状态有严格的依赖顺序)
  a. Uploading 正在上传
  b. Raw 已经存在于 ./storage/raw/ 下
  c. Recognizing 正在由mineru进行解析处理/正在由opencv和whisper进行解析并对齐处理
  d. Cliping 用clip做向量化处理
  e. Structuring 正在由deepseek生成结构化大纲
  f. Ingesting 将数据注入数据库中
  g. Ready 完成所有处理
1. aseet_raw_path 资产的原始路径(方便api调用)
2. asset_processed_path 资产的处理路径(方便api调用)

### 全局资产管理:(单例模式)

1. assets_number: 资产总数量
2. assets_queue: 维护一个待处理资产队列,Raw状态入队,Ready状态出队,暂时同一时间只能处理一个资产(考虑到当前24GB的显存)
3. assets_status: 资产的全局状态
  a. Uploading: 有资产正在上传
  b. Handling: 触发队列处理时
  c. Waiting: 队列未被处理或者为空

## 会话管理

### 单一会话管理

1. chat_id 会话名字
2. chat_message 包括
 a. role: 说话人
 b. message：信息
1. status: 会话状态
     a. Preparing 结构化处理问题
     b. Researching 搜索
     c. Evaluating 检验是否充足
     d. Strengthening 增强回答
     e. Finalizing 组织最后答案

### 全局会话管理
1. chats_number: 会话的总数量
2. chats_status:
  a. Querying
  b. Waiting

## 资产流动

```mermaid
graph TD
    %% 样式定义 - 保持你的现代配色
    classDef source fill:#E3F2FD,stroke:#2196F3,stroke-width:2px,rx:10,ry:10;
    classDef process fill:#FFF3E0,stroke:#FF9800,stroke-width:2px,rx:5,ry:5;
    classDef storage fill:#F3E5F5,stroke:#9C27B0,stroke-width:2px,rx:15,ry:15;
    classDef result fill:#E8F5E9,stroke:#4CAF50,stroke-width:2px,rx:8,ry:8;

    %% 去掉背景色，改用浅灰色虚线边框增强高级感
    style Input_Layer fill:none,stroke:#CFD8DC,stroke-width:1px,stroke-dasharray: 5 5
    style Extraction fill:none,stroke:#CFD8DC,stroke-width:1px,stroke-dasharray: 5 5
    style Storage fill:none,stroke:none

    %% 输入层
    subgraph Input_Layer [Uploading]
        PDF((PDF文件)):::source
        Video((视频文件)):::source
    end

    %% 处理层
    subgraph Extraction [Recognizing]
        Data_Blocks[文本块 / 图与表格]:::process
        Media_Slices[语音文本 / 视频切片]:::process
    end

    %% 逻辑连接
    PDF -- "mineru" --> Data_Blocks
    Video -- "opencv (视觉)<br/>whisper (语音)" --> Media_Slices

    %% 汇聚点
    Data_Blocks & Media_Slices -- "clip (Cliping)" --> Vector[向量化数据]:::process
    Data_Blocks & Media_Slices -- "LLM (Structuring)" --> Outline[结构化大纲]:::result

    %% 存储层
    subgraph Storage [ ]
        Milvus[(Milvus 数据库)]:::storage
    end

    Vector -- "Ingesting" --> Milvus

    %% 布局优化
    direction TB
```

## 会话流动

```mermaid
graph TD
    %% 样式定义
    classDef start_end fill:#E3F2FD,stroke:#2196F3,stroke-width:2px,rx:10,ry:10;
    classDef logic fill:#FFF3E0,stroke:#FF9800,stroke-width:2px,rx:5,ry:5;
    classDef verify fill:#F3E5F5,stroke:#9C27B0,stroke-width:2px,rx:15,ry:15;
    classDef success fill:#E8F5E9,stroke:#4CAF50,stroke-width:2px,rx:8,ry:8;

    %% 节点定义
    Q(问题):::start_end
    Metrics[证据检索指标]:::logic
    Search[数据库检索 <br/> searching]:::logic
    Eval{充分性评估 <br/> Evaluating}:::logic
    Strengthen[增强验证 <br/> Strengthening]:::verify
    Sandbox[沙盒 / 视觉验证]:::verify
    Result([结果]):::success

    %% 流程连接
    Q -- "LLM (Preparing)" --> Metrics
    Metrics --> Search
    Search --> Eval

    %% 循环与分支
    Eval -- "不充分" --> Search
    Eval -- "指向" --> Strengthen

    Strengthen -- "需验证" --> Sandbox
    Strengthen -- "无需验证<br>LLM" --> Result
    
    Sandbox -- "LLM" --> Result

    %% 子图修饰 (透明背景)
    style Process_Loop fill:none,stroke:#CFD8DC,stroke-width:1px,stroke-dasharray: 5 5

    subgraph Process_Loop [验证与增强闭环]
        Eval
        Strengthen
        Sandbox
    end

    %% 布局微调
    direction TB
```

