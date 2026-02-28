## configes

> 配置中心

*calibrator: 校准全局配置中的路径*

- magic-pdf.json: PDF解析的配置
- video_config.yaml: 视频解析配置
- milvus_config.yaml: milvus数据库的配置
- model_config.yaml: 模型与环境python解释器路径的配置
- strategies.yaml: LLM策略的配置

## core

> 核心中枢

- prompts/: LLM交流中各节点的提示词
- prompts_manager: 提示词管理,渲染提示词
- assets_manager: 资产管理,负责资产从上传到注入数据库全流程
- chats_manager: 会话管理,负责会话从提问到给出回答全流程
- services_manager: 服务管理,负责给资产/会话管理提供统一服务调度

## deploy

> 基础底座

*installer: 安装docker容器并配置清华源*

- docker-compose: docker配置,主要包括milvus(minio)和redis

## envs

> 环境中心

*downloader: 下载服务所需的各个环境*

- DocRecognize: 负责PDF解析,被pdf_recognize使用
- VideoRecognize: 负责视频解析,被video_recognize使用
- DataStream: 负责数据流动,被clip_work/milvus_ingest/structure_generate/strengthened_search使用
- SandboxInference: 负责沙盒验证,被sandbox_inference使用
- VisualInference: 负责视觉验证,被visual_inference使用
- AgentLogic: 负责后端调度与前后端衔接

## logs

> 日志中心

## models

> 模型权重中心

## services

> 底层服务

### original

> 最底层工具

- mineru_worker: 负责识别PDF内容/区块/...
- opencv_worker: 负责提取视频关键帧,关键帧过于稀疏时按时间补帧
- whisper_worker: 负责转录视频语音
- qwenvl_worker: 负责识别图片,提取语义
- sandbox_worker: 负责验证计算/公式/代码等
- search_worker: 负责从数据库中获得匹配度最高数据

### wrapper

> 给服务管理提供统一的接口和返回

- pdf_recognize: 调度mineru_worker,解析PDF
- video_recognize: 调度opencv_worker/whisper_worker,解析视频
- clip_work: 使用clip对资产进行向量化对齐
- milvus_ingest: 将向量化后的资产数据注入milvus数据库
- structure_generate: 向LLM输入解析内容,输出结构化大纲
- strengthened_search: 调度search_worker,搜索证据
- sandbox_inference: 调度sandbox_worker,沙盒验证
- visual_inference:调度qwenvl_worker,视觉验证

## storage

> 数据储存中心

- chats: 会话数据储存
- raw: 原始资产储存
- processed: 解析后资产储存
- asset_registry: 资产状态监控
- db_data: docker容器挂载

## web

> 前后端衔接/前端开发

- api: api编写
- main: 后端主程序
- frontend: 前端开发