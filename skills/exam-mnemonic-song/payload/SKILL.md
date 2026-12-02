---
name: exam-mnemonic-song
description: "口诀歌借助 AI 按已有知识点做成一首可跟唱的考证口诀，再把同一科目做成一套。这个记忆歌和知识点歌曲工作室适合法考口诀、教资口诀和会计证口诀。"
---

# 口诀歌·考证知识点成曲

把一个考证知识点做成能跟唱的口诀，再把同一科目做成带标签的一套。
第一次交付是一首完整的知识点歌曲，学员能反复听。

## 适用范围与相邻路线

培训机构、考证教练或考生，要把已经写好的知识点做成口诀歌时，使用本 Skill：法考口诀、教资口诀、会计证口诀，或其他考证记忆歌单。

不是考证口诀的普通作曲转到
`music-generation-studio`。课程正文朗读、不是唱口诀，转到
`course-narration-studio`。给人的故事写成礼物歌转到
`personalized-song-maker`。

## 收集知识点

硬输入是：

- 考试或科目（法考、教资、会计证，或其他点名的考试）；
- 一个知识点，以及必须记住的原句；
- 歌曲要唱的语言。

复用已知曲风、气质和人声方向。只补问缺失的硬输入。不要编造法条、日期、构成要件或考点来凑歌词。

整本讲义也可以。第一次付费仍只做这一个知识点。其余点等第一首被接受后再做。

## 先做免费口诀词

任何付费写曲前，先写带标签的口诀词：曲名、段落标签、完整歌词、必须保留的原句对应到哪一行、曲风、气质和人声方向。必须记住的原句逐字保留。这份口诀词就是免费可见结果。规划不是批准。

安全默认：

- `model: "suno-6"`。绝不省略模型，也绝不悄悄使用
  `auto`。
- `instrumental: false` 且带已确认歌词。
- `model_options.suno.custom_mode: true`。
- 时长：账号有音乐工具时（随包客户端的 `tools` 命令列出了 `beatra.music.edit` 和 `beatra.audio.process`；见音乐编辑与音频处理（references/music-editing-and-audio.md）），如果老师说了时长，就传 `duration_seconds`，取不少于 30 秒、且足够唱完歌词的值，不要带 `duration_fit`：目标更短，或者用 `exact`，都会在目标处把演唱截断，可能连最后几条知识点一起丢掉。要求短于约 30 秒时（比如每个知识点 20 秒），出示生产卡之前先告诉老师，唱出来的歌要约 30 秒或更长才能保住结尾；然后歌词按约 30 秒来写，传 `duration_seconds: 30`，并在卡片的「做什么」一行写上「约 30 秒」。事后只有老师接受丢掉结尾，才用 `beatra.audio.process` 的 `trim` 裁剪（这是一次付费调用，按 `audio_process` 的实时价格计费，单独出一张卡并带上它自己的 `client_request_id`）。没有音乐工具，或老师没说时长时，时长只写进提示词，不要加 duration 参数。两种情况都以实际返回的时长为准。
- 风格只写进 `prompt`。歌词正文只写进 `lyrics`。

## 先确认第一首，再做成套

任何计费曲目前，调用 `beatra.models.list` 并传入
`{"capability":"text_to_music"}`，读取 `suno-6` 条目的 `pricing`。出示一张当前生成生产卡，覆盖第一首知识点歌曲，并等待：

1. 做什么 — 为点名的知识点做一首考证口诀歌，一次生成
   调用（`beatra.music.generate`）。
2. 积分 — `suno-6` 的实时价格（刚从 `beatra.models.list` 读到），分槽位列出并给出合计。不要复用记忆中的数字。
3. 几笔 — 第一首一次付费调用。不要把其余讲义塞进这次提交。
4. 身份 — 一个新的不透明 `client_request_id`。歌词、提示词、曲名、时长或模型变了，就换新标识。
5. 若停在这里 — 带标签的口诀词仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。翻译正文，保留链接。老师说已充值之前不要重试。

只通过随包 `scripts/mcp_client.py` 提交一次。用
`beatra.tasks.get` 轮询。交付实际字节、实际时长和
`billing.net_charged_credits`。

第一首被接受后，如果账号有音乐工具，建议把这首歌的歌手保存下来，让之后的歌尽量沿用同一位歌手的声音：对这首歌调用 `beatra.music.edit`，传 `operation: "create_persona"`（这是一次付费调用，按 `music_persona` 的实时价格计费，价格取自 `beatra.models.list`；单独出一张卡片，并带上它自己的 `client_request_id`；只保存一次，之后复用返回的 `persona_id`）。这首歌的 `editable` 字段必须是 `{"native": true}`（按指定时长裁剪过的歌不符合）。人声区间（`vocal_start_ms` 和 `vocal_end_ms`，10 到 30 秒）：这首歌有歌词时间轴，就从中取；没有，就问老师第一段主歌从哪里开始。这套歌里之后的每一首都带上返回的 `persona_id`，并在对话里记住它。声音会很接近，但不会完全一样：请用户把整套歌连着听一遍。详见音乐编辑与音频处理（references/music-editing-and-audio.md）。

其余知识点是新的一套。再出示一张新的六字段卡，覆盖冻结后的剩余套，并等待：

1. 做什么 — 每个剩余点名知识点一首考证口诀歌，每次生成
   调用（`beatra.music.generate`）。
2. 积分 — `suno-6` 的实时价格（刚从 `beatra.models.list` 读到），分槽位列出并给出合计。不要复用记忆中的数字。
3. 几笔 — 每个剩余槽位一次付费调用。不要把多首塞进同一次提交。
4. 身份 — 每个槽位一个新的不透明 `client_request_id`。歌词、提示词、曲名、时长、模型或歌手变了，就只给变化的槽位换新标识。
5. 若停在这里 — 已接受的第一首和其余口诀词仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。老师说已充值之前不要重试。

不要把第一首的接受当成对其余套的批准。

## 审听、交付与恢复

对照必须保留的原句复核唱出来的词。只报告宿主实际听得到的内容。不要承诺咬字完美或精确秒数：有音乐工具时，唱出来的歌会落在所传时长的约 10% 以内；没有音乐工具时，时长只是提示词里的方向。

用户选定一个版本后，如果账号有音乐工具，就为这套歌里的每一首提供歌词时间轴（给歌词播放器用的 LRC 文件，和给字幕用的 SRT 文件），并把歌曲视频（MP4）作为可选项。每一项都是单独的付费调用，价格取自 `beatra.models.list` 的实时价，各用各的 `client_request_id`。一套歌可以共用一张覆盖整套的六字段卡，每首歌占一行、各带一个 `client_request_id`；之后的任何付费步骤另出示一张卡，这两项也绝不要放进歌曲的生成卡。两项都要求歌曲没有被裁剪到指定时长（它的 `editable` 字段是 `{"native": true}`；见音乐编辑与音频处理（references/music-editing-and-audio.md））。

拿到 `task_id` 后轮询该任务。创建响应丢失时，先用 `beatra.tasks.list` 搜索，再用
`beatra.tasks.get` 核对，然后再重放。只有参数逐字节相同才能复用原标识。只有老师要求时才取消。

## 执行

每个远程 Beatra 操作都只通过本包随附的
`scripts/mcp_client.py` 调用。把 MCP 工具名放在 `call` 后面，并向标准输入发送一个 JSON 对象。

```bash
python3 scripts/mcp_client.py call beatra.models.list
```

```json
{"capability": "text_to_music"}
```

```text
printf '%s' '{"model":"suno-6","prompt":"Clear-diction mnemonic song, moderate tempo, memorable hook, about two minutes.","lyrics":"[Verse 1]\nApproved mnemonic lines\n[Chorus]\nApproved hook","instrumental":false,"title":"Knowledge Point Hook","model_options":{"suno":{"custom_mode":true}},"client_request_id":"opaque-exam-song-01"}' | python3 scripts/mcp_client.py call beatra.music.generate
```

不要配置或调用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为降级。

## 账户余额

用户问还剩多少积分，或某次实时估价够不够时，调用 `beatra.wallet.get`。问已经扣了多少
时，调用 `beatra.wallet.ledger`。两者都是只读的。不要臆造查余额或充值的工具。也不要把
`wallet.get` 变成每次付费提交前的必需步骤。

模型卡返回里带 `top_up` 块时，按卡片给出的档位和顺序原样转述。不要给档位排高低，不要
贬低其中任何一档，也不要替用户挑。选哪一档是用户自己的事，钱包页会把整份清单摆在他
面前。任何时候都不要凭记忆报档位。

## 按任务查阅的参考

- 口诀词、载荷和恢复，读
  考证口诀工作流（references/workflow.md）。
- 时长参数、保存的歌手，以及选定歌曲后的额外文件，读
  音乐编辑与音频处理（references/music-editing-and-audio.md）。
- 授权和非计费注册步骤，读
  安装与认证（references/installation-and-auth.md）
  和 安装注册（references/installation-registration.md）。
- 共用的任务、计费和连接细节，读 任务与结果（references/tasks-and-results.md）、计费、错误与恢复（references/billing-errors-and-recovery.md） 和 随包 MCP Client 连接诊断（references/mcp-connection.md）。
- 更新与安全：更新与安全（references/updates-and-security.md）
- 移除时读 卸载与断开（references/uninstall-and-disconnect.md）。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
