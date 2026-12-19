# InnerSource Summit 2026 合集 · 转写说明与校正记录

## 一、音频与切分

| 项 | 值 |
|---|---|
| 源文件 | InnerSource Summit 2026 YouTube 录像音频（33 段合并后压缩为 Opus） |
| 时长 | 46,566.47 秒 = 12:56:06 |
| 编码 | Opus，48 kHz 单声道，约 16.5 kbps |
| 分段 | 按 [音频目录](audio-index.md) 的 33 个演讲边界切分（`ffmpeg -c copy`，仅切包不重编码）；每段实测时长与 mp3 目录累计时长误差 ≤ 0.03 秒 |

切分依据：33 个单集 mp3 的时长累加 = 46,566.46 秒，与 opus 合集总时长 46,566.47 秒一致。
目录原缺 30 号段（29 → 31），不是转写遗漏。

## 二、转写配置
- 服务：AuralWise 语音转写
- 模式：标准档（词级时间戳）+ 说话人分离（diarization）；`asr_language=en`；`min_speakers=1, max_speakers=6`
- **未加 `initial_prompt`，未加 `hotwords`**（原因见下）
- 33 段分 33 个任务提交

| 轮次 | 状态 | 说明 |
|---|---|---|
| v1（prompt + hotwords） | 作废 | 提示词/热词泄漏成幻觉段落，见下 |
| v2（纯净参数，当前交付） | 交付 | 33 段全部完成 |
| 对照测试（5 个短片段） | — | 用于确认泄漏来源 |

33 段合计 12.94 小时音频。
### 为什么重跑：v1 的提示词泄漏

v1 请求里带了 initial_prompt 和 39 个 hotwords。结果 ASR 把提示词原文当成讲者的话输出：

- 168 段提示词原文（如 `Transcribe verbatim in English and keep technical terms...`），合计约 49 分钟，
  出现在 27 个段里（最多：09 号 22 段 / 6.4 分钟；05 号 15 段 / 4.2 分钟；27 号 15 段 / 4.0 分钟）
- 495 条 <0.4 秒的碎片插入停顿处：`Red Hat Linux` 116 次、`Red Hat Red Hat Red Hat` 103 次、
  `Google Chrome` 28 次、`Microsoft Office` 12 次等（词都来自 prompt / hotwords）

对照实验（同一段音频）：
- 去掉 prompt、保留 hotwords → 无泄漏
- 保留 prompt、去掉 hotwords → 整句泄漏仍在（该片段未复现，但全局统计确认）
- 全部去掉 → 正文恢复正常（例：05 号 240–256s 从提示词原文恢复为 "Then the second one is to install a good tool..."）

v2 质检：提示词原文 / Red Hat / Chrome / Office 等泄漏片段 **0 处**。
仅剩 47 条 <0.4 秒的 `Thanks for watching!` / `See you next time.` 静音幻觉，渲染时已整条剔除。
（另外 5 条 `/` 等无意义碎片未检出，若发现可人工删。）

## 三、校正记录

校正为纯字符串替换（全局词表 + 分段词表）；共命中 **547 处**。

### 全局（514 处）

| 类别 | 原写法（出现次数） | 改为 |
|---|---|---|
| 主题词大小写/粘连 | `inner source` 196、`Intersource` 82、`inner-source` 49、`Inner Source` 40、`our source` 24、`Innosource` 12、`intersource` 8、`InnoSource` 6、`Innersource` 5、`Inner source` 4、`innersource`、`inner-sourced` | `InnerSource` |
| 术语 | `trusted committer` 15、`trusted committers` 4 | `Trusted Committer(s)` |
| 术语 | `company brain` 17、`company-brain` | `Company Brain` |
| 产品名 | `Finos` 13、`finos` | `FINOS` |
| 产品名 | `GitHub copilot` 1、`Github` 1、`copilot` 2、`CoPilot` 1、`co-pilot` 1、`co-pilots` 1 | `GitHub Copilot` / `Copilot` |
| 人名 | `Denise Cooper` 3、`Denise` | `Danese Cooper` / `Danese` |
| 人名 | `Shane Coughlin` | `Shane Coughlan` |
| 人名 | `Mishari Mukbil` | `Mishari Muqbil` |
| 人名 | `Wiki Li` | `Wiky Li` |
| 人名 | `Yoshizaki Kobayashi` | `Yoshitake Kobayashi` |
| 人名 | `Jerry Tang` | `Jerry Tan` |
| 人名 | `Zamfir Sircu` / `Zamfir-Circu` | `Zamfir-Circiu` |
| 人名 | `Thomas Fromoy` | `Thomas Froment` |
| 人名 | `Katrina Waugh` | `Katrina Warr` |
| 人名 | `Neil Dueck` | `Neil Douek` |
| 人名 | `Nathan Harvey` | `Nathen Harvey` |
| 人名 | `Else with Minty` | `Elspeth Minty` |
| 人名 | `Brittany A. Senes` / `Brittany I. Stennis` | `Brittany Istenes` |
| 人名 | `Shruti Birst` | `Shruti Bist` |
| 机构 | `ZRF` | `ZF` |
| 机构 | `CNSOS Commons`、`IntersourceCommons` | `InnerSource Commons` |

### 分段（33 处）

| 段 | 原文 → 校正 |
|---|---|
| 05 | `in the source community` → `in the InnerSource community`；`e-adoptions` → `AI adoption`；`air coding` ×4 → `AI coding`；`air adoption` → `AI adoption`；`the air to autopilot` → `the AI to autopilot` |
| 09 | `within the source` → `within InnerSource` |
| 12 | `more in the source.` → `more in InnerSource.` |
| 16 | `Neil Dueck` → `Neil Douek` |
| 18 | `your source` ×3 → `InnerSource` |
| 26 | `Dora` ×7 → `DORA` |
| 27 | `in the sources` → `in InnerSource`；`in the source plugins` → `InnerSource plugins` |

未动：口语赘余、断句、词序；`Thanks for watching!` 等静音幻觉片段整条删除（47 条）。

## 四、没敢改的（[存疑]）

以下词保留 ASR 原文，未替换，请按上下文自行判断：

| 段 | 词 | 为什么没改 |
|---|---|---|
| 15 | `Bellina` | 讲者任职机构名，无法确认拼写 |
| 20 | `Orgelpeace` | 讲者任职机构名（"open source strategist at …"），读近 Europace 但无法确认 |
| 13 | `Sovereign Air Foundation` | 机构名，读音不清 |
| 24 | `KEDOPS` | 项目名/技术名，无法确认 |
| 27 | `Peter Smolich` | 人名拼写（可能为 Smulovics），无依据 |
| 27 | `Mark`（TD Bank） | 只有名、无姓 |
| 27 | `Ocera` | FINOS 项目名，无法确认 |
| 08 | `Concetti` | 上下文 "collaboration didn't suddenly appear with Concetti" 含义不明 |
| 01 | `Frederic Sycomore`、`Ken Schorr`、`Mia Westermann` | 社区人名拼写，未确认 |
| 02 | `HBB TV` | 应为 HbbTV，但属大小写规范化，未动 |
| 03 | `Cobb`/`Addie Cobb` | 仅标题有；正文未出现 |

## 五、说话人映射

| 段 | 映射 | 依据 / 置信度 |
|---|---|---|
| 01 | SPEAKER_0 = Shane Coughlan；SPEAKER_1 = 主持人B（未自报姓名） | 0 自报姓名；1 仅是另一位主持人，无姓名线索 |
| 09 | SPEAKER_0 = Sarah Novotny；SPEAKER_1 = 主持人（未自报姓名） | 0 自报；1 为提问者，无姓名 |
| 21 | SPEAKER_1 = Kelsey Hightower；SPEAKER_0 = Addie Cobb（按标题推断） | 1 在结尾被称呼 "Kelsey"；0 为对话主持，标题中的另一人，但正文未自报姓名 |
| 22 | SPEAKER_0 = Micaela Eller；SPEAKER_1 = David Spinks | 开头互称：0 称呼 "David"，1 称呼 "Michaela" |
| 24 | SPEAKER_0 = Oscar Lobaton Salas；SPEAKER_1 = Juan David Arguello Plata | 0 介绍 "then Juan will show…"；1 说 "Okay, Oscar…" |
| 27 | SPEAKER_0 = Rob Moffat（FINOS）；SPEAKER_2 = Mark（TD Bank）；SPEAKER_3 = Peter Smolich（Morgan Stanley）；SPEAKER_4 = Elspeth Minty（RBC Capital Markets）；SPEAKER_1 = 未确认嘉宾（仅 24 段、0.6 分钟） | 各自自报姓名/机构；SPEAKER_1 发言过少无法确认 |
| 其余 27 段 | 单人声纹 = 标题演讲者 | 每段仅 1 个说话人，且多数首段自报姓名与标题一致；10、17、19、28、31 无自报，按标题对应 |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。标「未自报姓名 / 未确认」者不推断姓名。

## 六、交付文件
```
full-transcript/
├── innersource-summit-2026-full-transcript.md   全部 33 段，全程时间戳 HH:MM:SS + 说话人 + 目录
├── innersource-summit-2026-full-transcript.txt  纯正文（约 62 万字符 / 11.1 万词）
└── innersource-summit-2026-full-subtitles.srt   13,047 条，全程时间，含 [说话人]
talks/
├── NN - 标题.md     单段稿（段内相对时间戳 + 说话人表）
├── NN - 标题.txt
└── NN - 标题.srt
notes/
├── audio-index.md          音频目录（各段起点与时长）
└── transcription-notes.md  本文件
```
