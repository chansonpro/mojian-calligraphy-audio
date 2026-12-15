# 墨语 · AI 书法讲解员 — 演示音频

XSwitch 比赛确定性演示用讲解音频。由 `generate.py` 通过 Microsoft Edge Neural TTS 生成，语音 `zh-CN-XiaoxiaoNeural`，语速 -8%。

## 文件

| 文件 | 内容 | 时长 |
|---|---|---|
| `00-intro.mp3` | 开场，介绍三件法帖 | ~15s |
| `01-lantingxu.mp3` | 王羲之《兰亭序》 | ~27s |
| `02-jizhiwendao.mp3` | 颜真卿《祭侄文稿》 | ~28s |
| `03-hanshitie.mp3` | 苏轼《黄州寒食帖》 | ~28s |
| `04-outro.mp3` | 收尾 | ~15s |

`manifest.json` 记录每段音频的完整讲解词。

这些文件通过 `raw.githubusercontent.com` 公网访问，供 XSwitch 路由的 `playback` / `endless_playback` 直接引用。
