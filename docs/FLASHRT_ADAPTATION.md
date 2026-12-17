# FlashRT 适配说明

## 流程与边界

原项目通过本地 Qwen3-ASR 和 Ollama 完成推理。适配后，宿主机管理 FlashCLI、模型权重和 FlashRT 运行环境。容器仅通过 HTTP 发送音频或文本。FFmpeg 仍负责音频提取、静音检测、视频编码和字幕合成。

`run.py` 依次执行转写、整理句子、术语纠错、分章导读、文字稿和视频切片。竖屏合成由 `step6_vertical.py` 单独执行。FastAPI 保留任务、章节、文件和竖屏接口，并提供任务恢复入口。

## 模块

| 模块 | 调整 |
|---|---|
| `config.py` | 读取 JSON 和环境变量，分开保存 Bundle Ref 与 HTTP 模型 ID |
| `flashrt_client.py` | 封装模型列表、ASR multipart、聊天和向量请求，校验响应并限制重试 |
| `step1_asr.py` | 保留静音分段，逐段上传 WAV，保存相对时间戳并只加一次视频偏移 |
| `llm.py` | 保留 chat 调用，严格解析 JSON，有限重试，按配置限制输入 |
| `segmenter.py` | 使用真实 Embedding，校验索引、维度和数值，保留语义谷、停顿、转折词和章长算法 |
| `step3_correct.py` / `step4_chapters.py` | 保留术语纠错和导读提示词，保存纠错检查点、向量和章节计划 |
| `run.py` / `service.py` | 按阶段检查所需服务，记录耗时，校验断点身份，管理单任务队列 |
| `envcheck.py` / 安装脚本 | 检查容器本地依赖和模型接口，不管理宿主机进程 |

旧本地模型加载、GPU 显存处理、Ollama 启停和下载流程已移除。Windows 图形入口和系统服务安装入口已移除。现有视频、字幕、标题、导读及复核报告的目录结构继续使用。

## 接口

ASR 使用 `POST /v1/audio/transcriptions`，上传 `file`、`model`、`response_format=verbose_json` 和两种 `timestamp_granularities[]`。优先使用句级时间戳，只有词级时按文本标点归组，只有文本时使用该音频段的已知边界并标记 `timing_source=chunk`。静音段不请求模型。返回空文本或非法时间戳会失败。

LLM 使用 `POST /v1/chat/completions`，发送非流式 messages 和 max_tokens。只解析正文，剥离成对的思考标签和单个 JSON 代码围栏。默认通过提示词要求 JSON。只有确认服务支持后才将 `llm_response_format` 设为 `json_object`。默认 4096 是所查 Bundle 的服务默认上下文预算，须与实际 `--max-seq` 一致。应用用 UTF-8 字节数和模板余量做保守估算，长章节按段生成摘要后汇总。估算不能替代模型 tokenizer。

Embedding 使用 `POST /v1/embeddings`，默认传文本数组。按响应的 index 恢复顺序，拒绝重复索引、空向量、零向量、非有限值和维度变化。`embedding_batch_supported=false` 时逐条发送字符串。缓存身份包含文本、模型 ID、Bundle Ref 和相关配置。旧缓存不会匹配。

HTTP Key 可留空。模型请求超时不会自动重发可能已经执行的推理请求。连接建立失败、限流和安全的只读查询采用有限重试。JSON 正文解析失败按配置有限重试。

## 断点与运行方式

任务身份包含视频内容 SHA-256、模型配置、目标时长和相关源码摘要。身份不匹配时必须使用新的输出目录。阶段结果带摘要校验，ASR 逐段、术语逐句和章节导读分别保存检查点。

多模型常驻时直接运行完整流程。内存不足时先完成阶段 1，再运行 2 和 3，接着单独生成阶段 4 的向量切点计划，切回 LLM 后生成导读，最后导出。各阶段只检查实际需要的模型。人工在宿主机切换模型，应用不执行宿主机命令。

## 依据

依据 [ASR 模型页](https://flashhub.top/models/Qwen/Qwen3-ASR-1.7B-with-Qwen3-ForcedAligner-0.6B?repo=flashrt-spacemit/Qwen3-ASR-1.7B-with-Qwen3-ForcedAligner-0.6B)、[Qwen3-8B Bundle README](https://flashhub-cdn.aodianyun.com/repo/354/versions/543/README.md) 和 [Embedding Bundle README](https://flashhub-cdn.aodianyun.com/repo/353/versions/537/README.md)。读取时 ASR 1.0.0 元数据标记为 private、pre-release，发布范围需另行确认。实际设备版本和服务参数需通过 Bundle help、模型列表和实测核对。
