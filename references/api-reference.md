# 接口速查（35 个）

> 这些接口由本项目的 `/api/agent/**` 与已有生成接口提供。
> 调用方式：`{软件地址}/api/agent/...`，软件地址由技能启动时向用户询问。
> 统一返回体：`{"success": true|false, "msg": "失败原因", "data": {...}}`。**`success=false` 时必须读 `msg` 并据此修正，不要盲目重试。**
>
> ⚠️ 2026-11-29 起 `XS_SCENE.BACKGROUND_NAME` 已删除：分镜**没有「背景场景名」这个字段**。
> 场景/道具参考图改成「**素材名出现在本镜正文或摘要里**」自动入池（见 `01-scene-prompt-spec.md`）。

## 环境 / 体检

| 工具名 | 方法与路径 | 参数 | 关键返回 |
|---|---|---|---|
| `whoami` | `GET /api/agent/whoami` | — | `ok` `publicBase` `note`。`ok=false` = 推出来的是内网地址（127.0.0.1/localhost），外部打不开 |
| `setupCheck` | `GET /api/agent/setup-check` | — | `ok` `ready` `checks[]{item,ok,status,hint}` `todo[]` `next` `bookCount` |
| `health` | `GET /api/agent/health` | `bookId?` | `ok` `comfyui` `llm` `gpu` `lock` `issues[]` `verdict`。出片前/出片失败后看这个 |

## 读

| 工具名 | 方法与路径 | 参数 | 关键返回 |
|---|---|---|---|
| `listBooks` | `GET /api/agent/books` | — | `[]{bookId,bookName,chapterCount,orientation(竖屏/横屏),sceneSize,videoAspectRatio,picStyle}` |
| `listChapters` | `GET /api/agent/book/{bookId}/chapters` | — | `bookName` `orientation` `sceneSize` `chapters[]{chapterId,chapterNumber,title,sceneCount,videoCount,done}` |
| `getBookContext` | `GET /api/agent/book/{bookId}` | — | `picStyle` `peopleStyle` `videoStyle` `pictureSize` `sceneSize` `maxDurationPerScene` `hanziPerSecond` `people[]{name,ageType,six,desc,hasPicture,hasVoice}` |
| `listAssets` | `GET /api/agent/book/{bookId}/assets` | — | `assetId` `type`(场景/道具) `name` `desc` `hasPicture` |
| `listScenes` | `GET /api/agent/chapter/{chapterId}/scenes` | `bookId?` `withPrompt?`(默认 true) | `scenes[]{sceneId,sceneIndex,duration,summary,hasVideo,videoUrl,speechHanzi,retryCount,prompt}`。**摘要字段叫 `summary`**（旧版叫 `backgroundName`，2026-11-29 已删） |
| `validateScenePrompt` | `POST /api/agent/scene/validate` | form: `prompt` `sceneId?` `bookId?` | `ok` `errors[]` `warnings[]` `lineCount` `duration` `autoDuration` `maxDuration` `overLimit` `speakers[]` `knownNames[]` |
| `extractFrames` | `GET /api/agent/frames` | `sceneId` `fps=1` `from?` `to?` `width=384` `max=24` | `totalFrames` `returned` `truncated` `frames[]{sec,url,path}` |
| `checkSceneVideo` | `GET /api/agent/check` | `sceneId` | `pass` `issues[]` `expectedDuration` `actualDuration` `durationDelta` `hasAudio` `audioDuration` `width` `height` `blackSeconds` |
| `getVoiceResult` | `GET /api/agent/voice/result` | `taskId` | `status`(generating/success/failed) `done` `path` `url` `message` |
| `getRetryStatus` | `GET /api/agent/retry/status` | `sceneId` | `count` `maxRetry` `remaining` `lastCheck` |
| `listVoices` | `GET /api/agent/voices` | — | `count` `names[]`（音色库文件名，带扩展名；绑定音色时用） |

## 写

| 工具名 | 方法与路径 | 参数 | 关键返回 |
|---|---|---|---|
| `createBook` | `POST /api/agent/book/create` | form: `name` `orientation=(portrait/landscape)` | `bookId` `bookName` `orientation` `sceneSize` `pictureSize`。横屏只改画幅，分辨率走系统默认 |
| `importNovel` | `POST /api/agent/book/{bookId}/import-novel` | form: `text`(整本正文) | `imported` `totalChapters` `chapters[]{chapterNumber,title,textLength}` |
| `importScenes` | `POST /api/agent/book/{bookId}/scenes/import` | form: `text`(分镜全文，镜头之间用单独一行 `---`) | `bookId` `chapterId` `chapterCreated` `imported` `scenes[]{sceneId,sceneIndex,duration,lines}`。没章节会自动建「正片」 |
| `shortVideo` | `POST /api/agent/short-video` | form: `title` `orientation?` `text`(分镜全文，`---` 分隔) | 建项目 + 建章节 + 导分镜一步到位；返回同 `importScenes`，另加 `bookName` `tip` |
| `saveScenePrompt` | `POST /scene/modifyPrompt` | form: `sceneId` `prompt` `summary?` | `duration` `autoDuration` `maxDuration` `overLimit` `speechHanzi`。**不要传 duration**，写了行首时间会自动相加。**旧参数 `backgroundName` 已删**（2026-11-29），场景名写进 prompt 或 `summary` |
| `setCoherent` | `POST /api/agent/scene/coherent` | form: `sceneIds=2,3,5` `coherent=1` | `coherent` `updated[]` `missing[]`。**默认 0 = 不参考**（2026-11-29 起不再跟随书级开关），要参考必须显式传 1 |
| `savePeopleDesc` | `POST /api/agent/people/{peopleId}/desc` | form: `desc` | `peopleId` `name` `desc`。只改描述，不动 name/音色 |
| `savePeopleVoice` | `POST /api/agent/people/{peopleId}/voice` | form: `soundName`(来自 `listVoices`) | `peopleId` `name` `soundName` `soundPath`。只改音色一列，不会覆盖其他字段 |
| `saveAssetDesc` | `POST /api/agent/asset/{assetId}/desc` | form: `desc` | `assetId` `name` `type` `desc` |

## 生成

| 工具名 | 方法与路径 | 参数 | 说明 |
|---|---|---|---|
| `generatePeoplePicture` | `GET /people/aiGenerateOne` | `bookId` `id`(peopleId) `mode?` | **同步 1~3 分钟，会超时**。超时后等 90 秒查 `hasPicture`，禁止立刻重试（会撞全局生成锁）。`mode=api` = 走集群出图机（不占本机显卡，需先配好集群/服务码） |
| `generateAssetPicture` | `GET /asset/aiGenerate` | `id`(assetId) `mode?` | 同上 |
| `designVoice` | `POST /util/voiceDesign` | form: `voiceDescription` `text` `bookId?` | 异步，返回 `taskId` |
| `saveVoiceToLibrary` | `POST /util/voiceDesign/saveToLibrary` | form: `path` `name` `ageType?` `six?` | `path` 必须来自 `getVoiceResult` |
| `generateSceneVideo` | `POST /generate/video` | query: `sceneId` `reuseSeed?` | 异步，返回 `taskId`。一镜 10~30 分钟 |
| `getVideoProgress` | `GET /generate/progress` | query: `sceneIds`(逗号分隔) | `[]{sceneId,stage,stageText,percent,elapsedSec,etaSec,running,success,message}` |

## 返工

| 工具名 | 方法与路径 | 参数 | 关键返回 |
|---|---|---|---|
| `reportRetry` | `POST /api/agent/retry/report` | form: `sceneId` `note?` `checkResult?` | `allow` `count` `remaining` `reason`。提示词哈希未变时 `allow=false` |
| `resetRetry` | `POST /api/agent/retry/reset` | form: `sceneId` | 通过验收后清零 |

## 控制

| 工具名 | 方法与路径 | 参数 | 关键返回 |
|---|---|---|---|
| `stop` | `POST /api/agent/stop` | — | `stoppedScenes` `batchStopped` `comfyuiRestarted` `note`。只停任务/清队列，**不重启 ComfyUI**；被停的这一镜不写视频地址，需要重新生成 |
| `restartComfyUi` | `POST /api/agent/service/restart-comfyui` | — | `accepted` `next`。异步，1~3 分钟后查 `health`；有生成任务在跑会直接拒绝 |

## 取文件

| 工具名 | 方法与路径 | 参数 | 关键返回 |
|---|---|---|---|
| `videoStream` | `GET /api/agent/video/{sceneId}` | — | 成片流（支持 Range），可直接给用户播；没有成片返回 404 |
| `fileCheck` | `GET /api/agent/file-check` | `path` 或 `sceneId` | `path` `exists` `sizeMB` `allowed` `httpStatus` `reason` `shortUrl?` |

## 调用顺序速记

```
whoami / setup-check               （首次：地址通不通、环境齐不齐）
health                             （出片前 / 出片失败后）

getBookContext → listScenes
  → [每镜] validateScenePrompt → saveScenePrompt
  → scene/coherent                 （批量：要参考上一镜的传 1，其余保持 0）
  → [缺图] savePeopleDesc/saveAssetDesc → generateXxxPicture
  → [缺音色] listVoices / designVoice → getVoiceResult → saveVoiceToLibrary → savePeopleVoice
  → generateSceneVideo → getVideoProgress
  → checkSceneVideo + extractFrames
  → 通过: resetRetry ｜ 不通过: 改提示词 → validate → save → reportRetry → 回出片
```

短视频 / 广告（没有小说）：`short-video` 一步建好 → 上面从 `scene/coherent` 开始。

## 典型错误

| 报错 | 原因 | 改法 |
|---|---|---|
| `该分镜视频正在生成中，请勿重复点击` | 重复提交 | 等上一个跑完，别重试 |
| `正在生成中` / `busy` | 全局生成锁被别的任务占着 | 等，不要并发 |
| `音色文件不存在，本镜不生成` | 音色 wav 被清理过 / 没绑音色 | 让用户重新入库音色或换音色，别重跑视频 |
| `任务不存在（服务重启过…）` | 音色记录只在内存 | 重新 `designVoice` |
| `该分镜还没有成片` | 抽帧/体检前没出片 | 先出片 |
| `allow=false: 提示词与上次完全相同` | 没真改提示词 | 回去改，再走一遍 |
| `音色库里没有这个文件` | `soundName` 没带扩展名或不在库里 | 先 `GET /api/agent/voices` 对一下 |
