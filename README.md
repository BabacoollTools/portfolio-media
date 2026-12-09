# portfolio-media

Public hosting for the portfolio's **approved** short videos and the pipeline's reusable media, as GitHub
Release assets. Public on purpose: Metricool needs a public URL to publish a video. Nothing private here.

Managed by agents from `BabacoollTools/venture-studio` (`video/`, `marketing/video-pipeline.md`).
Do not commit files: everything lives in releases.

| Release tag | Assets |
| --- | --- |
| `footage` | Product footage reused across videos (`<product>--<file>.mp4`) |
| `voice` | ElevenLabs voiceovers cached by content hash (`<hash>.mp3`, `<hash>.json` timings) |
| `<video id>` | The approved render of one video (`<render hash>.mp4`, `-cover.jpg`) |

URL pattern: `https://github.com/BabacoollTools/portfolio-media/releases/download/<tag>/<asset>`.
