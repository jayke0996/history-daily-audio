# 史刻 · 朗读音频

云健（zh-CN-YunjianNeural）神经语音的预生成 mp3，每个文件对应一站的一个叙事步：`<课程id>__<步>.mp3`（步 = hook / s<场景序号> / after / summary）。

- 由主仓库 `history-daily/scripts/tts-build.mjs` 生成（edge-tts）。
- app 通过 jsDelivr 加载：`https://cdn.jsdelivr.net/gh/jayke0996/history-daily-audio@main/<文件>`。
- 内容为公开历史叙述的 TTS，无隐私信息，故公开托管。
