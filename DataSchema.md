## 资产状态机模型 (Asset Schema)

> 资产模型描述了从原始文件上传到向量化完成的完整生命周期, 系统通过 GlobalAssetManager 维护其在内存与 JSON 持久化层中的状态
 
### 核心资产对象 (Asset Object)

| 字段名 | 类型 | 说明 |
| --- | ---| ---|
| asset_id | str	| 唯一标识符, 当前使用文件名|
| asset_type | str | 枚举值：pdf, video |
| status | str | 状态机模型：UPLOADING, RAW, PROCESSING, READY, FAILED |
| asset_raw_path | str | 原始物理路径 |
|asset_processed_path | str	| 处理后目录路径 |
| create_time | str | 资产注册时间（ISO 8601 格式）|

### 资产大纲结构 (Outline Schema)

> 存储于 summary_outline.json 中, 通过 API /assets/structure 返回

``` JSON
{
  "title": "文档/视频标题",
  "summary": "全局摘要内容",
  "outline": [
    {
      "title": "章节名称",
      "level": 1,
      "page_or_time": "页码(int) 或 时间戳(str)",
      "sub_sections": []
    }
  ]
}
```

## 对话与推理模型 (Chat Schema)

> 对话模型由 ChatsManager 管理, 涵盖了多轮对话记录/引用来源及实时处理状态

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| chat_id | str | 唯一标识符 |
| chat_name | str | 会话名称（默认为 "New Chat"）|
| messages | list | 包含 MessageObject 的有序列表 | 
| status | enum | 推理引擎状态: PREPARING, RESEARCHING, EVALUATING, STRENGTHENING, FINALIZING, IDLE |
| evidence | list | RAG 证据池 |
| vlm_res | str	| 视觉增强反馈：针对视频或图片由视觉模型返回的描述 |
| created_at | float | Unix 时间戳 | 

### 消息对象 (Message Object)

> 对应代码中的 ChatMessage(BaseModel) 类

```JSON
{
  "role": "user", // 枚举: user, assistant, system
  "message": "用户提问内容或 AI 最终回答",
  "timestamp": "2026-03-01T17:35:00.000Z" // ISO 格式
}
```

## 向量数据库模式 (Vector/Milvus Schema)

> 根据 milvus_config.yaml 与写入逻辑, 多模态数据被统一平铺在向量空间中

### 集合结构 (Collection: academic_multimodal_assets)

| 字段名 (Field) | 类型 | 说明 |
| --- | --- | --- |
| id | Int64 | Primary Key, 自动增长 |
| asset_name | VarChar | 关联的 asset_id |
| modality | VarChar | 模态类型：pdf, video |
| content_type | VarChar	|内容细分：text_chunk (文本), frame_image (关键帧)|
| content_ref |	VarChar | 原始内容参考（文本原文或图片路径/URL）|
| timestamp |	VarChar | 视频帧对应的时间戳, PDF对应的页数 |
| coordinates | VarChar | PDF 坐标信息, 视频则为 "null" |
| vector | FloatVector | 768 维 嵌入向量 |