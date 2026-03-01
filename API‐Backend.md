> 本接口文档详细描述了 ContextMap 后端的资产上传/状态流转/结构化解析/状态监控及 AI 聊天推理相关接口

## 基础信息

* Base URL: http://<server-ip>:<port>/api/v1
* Content-Type: application/json (除文件上传外)
* 静态资源访问:
  * 源文件: /raw/{type}/{filename}
  * 处理后文件: /processed/{path}

## 资产上传模块 (Upload)

> 上传学术资产将 PDF 或 视频 文件上传至系统,系统会自动创建资产记录并进入处理队列
* URL: /upload/file
* Method: POST
* Content-Type: multipart/form-data
* 参数:
  | 参数名 | 类型 | 必选 | 说明 |
  | :--- | :--- | :--- | :--- |
  | file | File | 是 | 支持 .pdf, .mp4, .mkv, .mov 格式 |
* 响应示例:
   ```JSON
   {
    "status": "success",
    "asset_id": "paper_2024.pdf",
    "current_state": "Raw",
    "message": "File uploaded and added to processing queue."
    }
    ```
## 资产管理模块 (Assets)

### 触发队列同步
> 手动唤醒后台 Worker 消费任务队列，处理处于 Raw 状态的资产

* URL: /assets/sync
* Method: POST
* 响应: 返回 manager.start_queue_processing() 的执行结果

### 获取结构化大纲

> 当资产状态为 READY 时,获取系统解析出的 summary_outline.json 内容

* URL: /assets/structure
* Method: GET
* 参数:
  | 参数名 | 类型 | 必选 | 说明 |
  | :--- | :--- | :--- | :--- |
  | asset_id | string | 是 | 资产唯一标识（通常为文件名） |
* 响应示例 (成功):
  ```JSON
  {
    "status": "success",
    "data": { "title": "...", "sections": [...] },
    "message": "Outline retrieved successfully"
    }
    ```
* 响应示例 (处理中):
    ```JSON
    {
    "status": "processing",
    "current_step": "PROCESSING",
    "message": "Structure is not generated yet."
    }
    ```

### 获取预览信息

> 获取资产的预览路径及类型

* URL: /assets/preview
* Method: GET
* 参数: asset_id (string)
* 响应示例:
    ```JSON
    {
    "asset_id": "demo.pdf",
    "raw_path": "/raw/pdf/demo.pdf",
    "type": "pdf"
    }
    ```

## 聊天推理模块 (Chats)

### 创建新会话
> 初始化一个空的对话 Session

* URL: /chats/create
* Method: POST
* 响应: {"chat_id": "uuid-string"}

### 流式对话 (SSE)
> 基于服务器发送事件 (Server-Sent Events) 的推理接口
* URL: /chats/stream
* Method: GET
* 参数:
  | 参数名 | 类型 | 必选 | 说明 |
  | :--- | :--- | :--- | :--- |
  | chat_id | string | 是 | 会话 ID |
  | message | string | 是 | 用户提问内容 |
* 事件流 (Events):
  1. state_change: 推送当前推理状态（如：思维链状态）
     * Data: {"status": "reasoning"}
  2. message: 推送文本Token或结束状态
     * Data: {"content": "Hello", "status": "processing"}
     * Data: {"status": "completed"}
  3. error: 任务报错或并发锁限制

## 状态监控模块 (Status)

### 查询资产详情

> 查询特定资产的完整状态机信息或所有资产列表

* URL: /status/single_asset
* Method: GET
* 参数: asset_id (string, 可选)

### 查询全局资产统计

> 获取后台处理队列的压力情况、成功/失败统计

* URL: /status/global_assets
* Method: GET

### 查询活跃会话

> 查看当前内存中存在的会话详情或推理任务

* URL: /status/single_chat
* Method: GET
* 参数: chat_id (string, 可选)

### 查询全局推理引擎状态

> 监控 VRAM 占用情况及系统是否有正在进行的推理任务

* URL: /status/global_chats
* Method: GET

## 错误处理

> 系统采用标准的 HTTP 状态码进行错误提示

* 400 Bad Request: 参数错误或不支持的文件类型
* 404 Not Found: 找不到指定的 asset_id 或 chat_id
* 500 Internal Server Error: 文件系统异常或后台逻辑崩溃