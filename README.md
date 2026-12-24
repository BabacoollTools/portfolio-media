# portfolio-media

Public hosting for the portfolio's **approved** short videos. Public on purpose: Metricool needs a public
URL to publish a video. Nothing private here: only videos Michael approved for publication.

Managed by agents from `BabacoollTools/venture-studio` (`video/`, `marketing/video-pipeline.md`).
Files are committed as plain files (agent sessions cannot create GitHub releases):

| Path | Content |
| --- | --- |
| `<product>/<nnn>-<slug>.mp4` | Approved 9:16 render of one video (id = `<product>-<nnn>-<slug>` in venture-studio) |
| `<product>/<nnn>-<slug>-cover.jpg` | Its cover image |

URL pattern: `https://raw.githubusercontent.com/BabacoollTools/portfolio-media/main/<path>`.
Never commit drafts, voice files, footage or anything above 100 MB. A re-approved render replaces the file
(same path) in a new commit.

Every pull request here is reviewed by a second Claude before the merge, following `review.md` in
`BabacoollTools/venture-studio`.
