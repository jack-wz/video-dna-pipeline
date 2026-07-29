# Video DNA Pipeline

> 检测新视频 → MiMo 转录 → 生成 12 维 DNA 文件 → 上传 WeKnora 知识库

自动化流水线，用于视频频道（如微信视频号「吴越AI」）的知识库自动更新。每条视频被拆解为 12 个原子知识文件，涵盖开头策略、脚本结构、情绪设计等维度，最终上传到 WeKnora RAG 知识库。

## 12 维度 DNA 分析

| # | 维度 | 文件 | 说明 |
|---|------|------|------|
| 1 | 开头策略 | `01-hook.md` | 前3秒 hook 设计、悬念/冲突/反差手法 |
| 2 | 脚本结构 | `02-script.md` | 叙事结构、分段节奏、起承转合 |
| 3 | 情绪设计 | `03-emotion.md` | 情绪曲线、转折点、高潮设计 |
| 4 | 声音DNA | `04-voice.md` | 语速、语调、口头禅、配音风格 |
| 5 | 节奏DNA | `05-rhythm.md` | 剪辑节奏、停顿设计、信息密度 |
| 6 | 视觉设计 | `06-visual.md` | 画面构图、色调、特效、字幕样式 |
| 7 | 文字策略 | `07-text.md` | 标题文案、字幕文案、关键词植入 |
| 8 | 转化设计 | `08-cta.md` | CTA 策略、引导关注/点赞/评论 |
| 9 | 平台优化 | `09-platform.md` | 发布时间、标签策略、平台适配 |
| 10 | 受众心理 | `10-audience.md` | 目标人群、痛点、心理触发器 |
| 11 | 品牌签名 | `11-brand.md` | 个人标识、固定元素、品牌一致性 |
| 12 | 做与不做 | `12-rules.md` | ✅ 推荐做法、❌ 避免做法、反模式 |

## 流程概览

```mermaid
graph LR
    A[检测新视频] --> B[音频转录<br/>MiMo API]
    B --> C[生成12维DNA文件]
    C --> D[上传WeKnora知识库]
    D --> E[验证处理状态]
    E --> F[更新Index.md]
```

## 依赖

| 组件 | 用途 |
|------|------|
| [WeKnora](https://github.com/Tencent/WeKnora) | RAG 知识库框架，存储和检索 DNA 文件 |
| [小米 MiMo](https://github.com/XiaomiMimo) | 大模型平台，音频转录（mimo-v2.5） |
| `ffmpeg` | 音频提取 |

## 环境变量

```bash
export WEKNORA_API_KEY="your-api-key"
export WEKNORA_API_URL="http://your-weknora-host:8080/api/v1"
export WEKNORA_KB_ID="your-knowledge-base-id"
```

## 使用方式

本 Skill 为 [Craft Agent](https://github.com/craft-agent) 设计的技能文件。将其放入 workspace 的 `skills/` 目录即可使用：

```
skills/
  video-dna-pipeline/
    SKILL.md
    README.md
```

在对话中提及 `[skill:video-dna-pipeline]` 即可触发流水线。

### 手动执行

也可参考 `SKILL.md` 中的步骤手动执行各环节：
1. 检测未处理的新视频
2. 提取音频并转录
3. 生成 12 维 DNA 分析文件
4. 批量上传到 WeKnora 知识库
5. 验证处理状态
6. 更新索引

## 核心设计原则

- **Prose > Tokens**：YAML 是索引，Markdown 正文是知识
- **具体引用 > 形容词**：用具体案例替代泛泛而谈
- **负面约束最重要**：Anti-patterns 是最有价值的部分
- **每个文件自包含**：context-travels-with-chunk

## License

MIT
