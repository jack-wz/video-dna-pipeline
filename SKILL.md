---
name: "Video DNA Pipeline"
description: "检测新视频 → MiMo转录 → 生成12维DNA文件 → 上传WeKnora知识库。用于吴越AI视频频道的知识库自动更新。"
alwaysAllow: ["Bash", "Write", "Read"]
requiredSources:
  - weknora
  - xiaomi-mimo
  - wuyue-ai-media
---

# Video DNA Pipeline

自动化流程：检测新视频 → 转录 → 生成12维DNA分析 → 上传WeKnora。

## 关键路径

| 资源 | 路径 |
|------|------|
| 视频文件 | `/mnt/wuyue-ai-media/视频/*.mp4` |
| 封面图片 | `/mnt/wuyue-ai-media/封面/*.jpg` |
| 转录数据 | `data/optimized_results.json` |
| DNA输出目录 | `data/dna_{NN}_{slug}/` |
| 转录输出 | `data/transcriptions/` |
| WeKnora KB ID | `<your-knowledge-base-id>` |
| WeKnora API | `http://<your-weknora-host>:8080/api/v1/` |
| WeKnora API Key | `${WEKNORA_API_KEY}` |

## 执行流程

### Step 1: 检测新视频

```bash
# 列出所有视频文件
ls /mnt/wuyue-ai-media/视频/*.mp4 | sort

# 列出已有DNA目录
ls -d data/dna_*/ | sed 's|.*/||;s|/$||'

# 比较找出新视频（视频文件名 vs DNA目录名中的关键词）
```

对比逻辑：视频文件名格式为 `{标题}_{时间戳}.mp4`，DNA目录名为 `dna_{NN}_{slug}/`。需要从视频文件名提取标题关键词，与DNA目录名匹配。未匹配到的新视频需要处理。

### Step 2: 音频转录（如无已有转录）

检查 `optimized_results.json` 中是否已有该视频的转录。如果没有：

1. **提取音频**：`ffmpeg -i video.mp4 -vn -acodec pcm_s16le -ar 16000 -ac 1 audio.wav`
2. **MiMo转录**：使用 xiaomi-mimo API 的 mimo-v2.5 模型，发送音频进行转录
3. **保存转录**：写入 `data/transcriptions/{title}.md`

转录文件格式：
```markdown
---
title: "{视频标题}"
video_file: "{视频文件名}"
type: transcription
---

{转录文本}
```

### Step 3: 生成12维DNA文件

每个视频生成12个原子文件，输出到 `data/dna_{NN}_{slug}/` 目录。

**12个维度文件**：

| 文件名 | 维度 | 内容 |
|--------|------|------|
| `01-hook.md` | 开头策略 | 前3秒hook设计、悬念/冲突/反差手法 |
| `02-script.md` | 脚本结构 | 叙事结构、分段节奏、起承转合 |
| `03-emotion.md` | 情绪设计 | 情绪曲线、转折点、高潮设计 |
| `04-voice.md` | 声音DNA | 语速、语调、口头禅、配音风格 |
| `05-rhythm.md` | 节奏DNA | 剪辑节奏、停顿设计、信息密度 |
| `06-visual.md` | 视觉设计 | 画面构图、色调、特效、字幕样式 |
| `07-text.md` | 文字策略 | 标题文案、字幕文案、关键词植入 |
| `08-cta.md` | 转化设计 | CTA策略、引导关注/点赞/评论手法 |
| `09-platform.md` | 平台优化 | 发布时间、标签策略、平台适配 |
| `10-audience.md` | 受众心理 | 目标人群、痛点、心理触发器 |
| `11-brand.md` | 品牌签名 | 个人标识、固定元素、品牌一致性 |
| `12-rules.md` | 做与不做 | ✅推荐做法、❌避免做法、反模式 |

**每个文件必须包含5个标准章节**：

```markdown
---
video_id: "{NN}"
video_title: "{标题}"
dimension: "{dimension_key}"
dimension_label: "{维度中文名}"
granularity: "atomic"
related_dimensions: ["{相关维度1}", "{相关维度2}"]
---

## Summary
{一段话概述这个维度的核心发现}

## Analysis
{详细分析，使用具体引用而非形容词}

## Execution
{可执行的建议和模板}

## Anti-patterns ❌
{不要做什么，负面约束}

## Cross-references →
{与哪些维度相关，如何组合使用}
```

**核心原则**：
- Prose > Tokens：YAML是索引，Markdown正文是知识
- 具体引用 > 形容词："参考这条视频的开头" >> "使用冲击性开头"
- 负面约束最重要：Anti-patterns 是最有价值的部分
- 每个文件自包含：context-travels-with-chunk

### Step 4: 上传到 WeKnora

使用 WeKnora API 批量上传文件：

```python
import urllib.request, json, os

API_KEY = os.environ['WEKNORA_API_KEY']
BASE_URL = os.environ.get('WEKNORA_API_URL', 'http://localhost:8080/api/v1')
KB_ID = os.environ['WEKNORA_KB_ID']

def upload_file(file_path):
    import mimetypes
    boundary = '----WebKitFormBoundary7MA4YWxkTrZu0gW'
    filename = os.path.basename(file_path)
    content = open(file_path, 'rb').read()

    body = (
        f'--{boundary}\r\n'
        f'Content-Disposition: form-data; name="file"; filename="{filename}"\r\n'
        f'Content-Type: text/markdown\r\n\r\n'
    ).encode() + content + f'\r\n--{boundary}--\r\n'.encode()

    req = urllib.request.Request(
        f'{BASE_URL}/knowledge-bases/{KB_ID}/knowledge/file',
        data=body,
        headers={
            'X-API-Key': API_KEY,
            'Content-Type': f'multipart/form-data; boundary={boundary}'
        },
        method='POST'
    )
    with urllib.request.urlopen(req) as resp:
        return json.loads(resp.read())
```

### Step 5: 验证处理状态

上传后等待 WeKnora 处理完成：

```python
def check_status():
    req = urllib.request.Request(
        f'{BASE_URL}/knowledge-bases/{KB_ID}',
        headers={'X-API-Key': API_KEY}
    )
    with urllib.request.urlopen(req) as resp:
        kb = json.loads(resp.read())['data']
        return {
            'chunks': kb['chunk_count'],
            'processing': kb['processing_count'],
            'total': kb['knowledge_count']
        }
```

如果文档卡在 `failed` 状态，使用 reparse API 重新处理：

```python
def reparse(item_id):
    req = urllib.request.Request(
        f'{BASE_URL}/knowledge/{item_id}/reparse',
        data=b'',
        headers={'X-API-Key': API_KEY, 'Content-Type': 'application/json'},
        method='POST'
    )
    with urllib.request.urlopen(req) as resp:
        return json.loads(resp.read())
```

### Step 6: 更新 Index.md

将新视频添加到 `data/Index.md` 中，保持分类一致。

### Step 7: 更新转录数据

将新转录添加到 `data/optimized_results.json` 中。

## 批量处理脚本

对于多个新视频，使用并行上传：

```python
from concurrent.futures import ThreadPoolExecutor
import os, urllib.request, json

def batch_upload(directory, workers=20):
    files = [os.path.join(directory, f) for f in os.listdir(directory) if f.endswith('.md')]
    with ThreadPoolExecutor(max_workers=workers) as ex:
        results = list(ex.map(upload_file, files))
    return results
```

## 注意事项

1. **媒体目录只读**：`/mnt/wuyue-ai-media/` 是只读挂载，不能修改
2. **Embedding API Key**：如果 WeKnora 文档 chunks=0，检查 embedding 模型配置
3. **重复文件**：WeKnora 返回 HTTP 409 表示文件已存在（重复检测基于文件哈希）
4. **会话隔离**：DNA生成使用 `spawn_session` 创建独立会话，避免阻塞主会话
5. **MiMo转录**：结果在 `reasoning_content` 字段中，不是 `content`
6. **环境变量**：使用前请设置 `WEKNORA_API_KEY`、`WEKNORA_API_URL`、`WEKNORA_KB_ID`
