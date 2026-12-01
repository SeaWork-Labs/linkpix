# AI 视频全套件与分镜工具（`video*` / `storyboard`）

所有视频类 `generate` 仅提交任务并返回任务 ID，需按节奏轮询 `status` 至 `stage:"done"`（常规视频最长可达 40 分钟；`video-inspire` 见下文专属超时说明）。

## 1. `video` — AI 生视频（按秒自选 `duration`，实时目录，自带声音）

- **全模型自带声音**：台词、旁白、口播、BGM 与音效均由 `prompt` 控制。
- **实时模型目录、无默认模型**：`modelLabel` 必填，时长用 `duration` 显式传入（唯一固定时长的模型如 `Viduq2-turbo` 可省略）。积分按「每秒单价 × 时长」计价，**首次选型必先跑 `options`，报积分必先跑 `estimate`**。

### 标准流程与命令
```bash
# 1. 获取当前可用模型、时长规则、按秒单价、参考素材限制与活动角标
qhkit video options '{"queryParams":["modelLabel","models"]}'

# 2. 确定模型与时长后精准报价（带本地参考视频时会先上传计算时长）
qhkit video estimate '{"modelLabel":"Seedance2.0","duration":12,"uploadedVideo":"./素材/参考视频.mp4"}'

# 3. 用户确认后提交生成（支持本地路径或公网 URL）
qhkit video generate '{"modelLabel":"Seedance2.0","duration":12,"prompt":"户外工作灯广告，清晰中文口播介绍防水与超长续航","uploadedImages":["./素材/商品图.jpg"],"uploadedVideo":"./素材/参考视频.mp4"}'

# 4. 轮询状态
qhkit video status '{"videoTaskId":"task-123"}'
```

### 选型策略（以 `options` 实时返回为准）
- **默认推荐顺序**（用户未指定模型时）：`Seedance2.5` → `Seedance2.5 Flash` → `阿里wanx3.0` → `Seedance2.0` → `全能电商2.0`。首项标为推荐；若不满足本次条件（缺少必填参考图、时长超范围、不支持参考视频/音频、或 `maintenance: true` 维护中）则顺延下一项并向用户说明原因。
- `Seedance2.5` 与 `Seedance2.5 Flash` 为不同模型（Flash 按秒单价更低、支持 4 秒短版位、适合批量试素材），`modelLabel` 必须逐字写全，切勿互相顶替。
- **按需求过滤**：模仿运镜 → `supportsReferenceVideo: true`；自带配音/背景音 → `supportsReferenceAudio: true`；纯文字起步 → `referenceImageRequired: false`；超 15 秒长镜头 → 检查 `durationRange` 上限；`notice` 标「即将下线」的不再推荐。
- **提示词精细度**：`propertyTags` 标「精准」的模型（如 `Viduq3-turbo`、`阿里wanx3.0`），需先帮用户补全镜头、光影、材质与运镜后再提交，切勿只发一句话卖点。
- **参考素材规则**（逐模型见 `models` 返回）：
  - 参考图：`multi_reference` 支持多张（可带 `imageUsage`）；`first_frame` 仅 1 张；`first_last_frame` 传 2 张（首帧在前、尾帧在后，不带 `imageUsage`）。`referenceImageRequired: true` 且缺图时须先向用户要图。
  - 参考视频（`uploadedVideo`）：支持数组，受 `maxReferenceVideos`、`referenceVideoRules` 及部分模型的 `inputOutputDurationLimit`（参考视频总时长 + 生成时长上限）约束。
  - 参考音频（`uploadedAudio`）：受 `supportsReferenceAudio`、`maxReferenceAudios` 与格式要求（多为 wav/mp3）约束。
- **画幅与语言**：`orientationLabel` 以 `options` 为准（常见 `竖屏 9:16` 默认、`横屏 16:9`、`方屏 1:1`、`3:4`、`4:3`，部分支持 `超宽屏 21:9`）；`languageLabel` 可选；`count` 为 1–8（`supportsBatch: false` 时仅限 1）。

---

## 2. `video-quick` — 多图一键成片
```bash
qhkit video-quick generate '{"prompt":"户外工作灯广告","duration":8,"creative":"1","orientation":"landscape","language":"zh","uploadedImages":["./素材/图1.jpg","./素材/图2.jpg"]}'
qhkit video-quick status '{"videoTaskId":"123456"}'
```
参数：`uploadedImages` 1–7 张；`duration` 8–60 秒；`creative` `2`=创意成片、其余=真实成片；`orientation` `landscape|portrait|square`；`language` `zh|en`。

---

## 3. `video-replace` — 角色替换 / 模特换脸
```bash
qhkit video-replace options '{"queryParams":["characters"],"personal":false,"characterType":"REALITY"}'
qhkit video-replace generate '{"originalVideoUrl":"./素材/原视频.mp4","uploadedImages":["./素材/人物.jpg"],"duration":12}'
qhkit video-replace status '{"videoTaskId":"123456"}'
```
必填：原视频（本地或 URL）+ 1 张人物图（也可从角色库取 `icon`）+ `duration`（原视频秒数）。

---

## 4. `video-translate` — 多语言视频翻译 / 配音 / 对口型
```bash
qhkit video-translate generate '{"videoUrl":"./素材/带货视频.mp4","sourceLanguage":"zh","targetLanguage":"en","package":"全部"}'
qhkit video-translate status '{"videoTaskId":"..."}'
```
参数：`sourceLanguage` `zh|en`；目标语言 14 种（无 `ru`，可 `options` 查询）；允许源语言=目标语言（用于同语重配音/压字幕）；`package`：`全部`（字幕+语音+对口型）/ `字幕语音` / `仅字幕`。

---

## 5. `video-edit` — 去水印 / 去字幕 / 4K 超清画质提升
```bash
qhkit video-edit generate '{"action":"remove_watermark","urls":["./素材/视频.mp4"]}'
qhkit video-edit generate '{"action":"remove_subtitle","urls":["./素材/视频.mp4"]}'
qhkit video-edit generate '{"action":"video_super_resolve","urls":["./素材/视频.mp4"],"resolution":"4k","fps":60}'
qhkit video-edit status '{"videoTaskId":"VIDEO_EDIT:xxxxx"}'
```
`action` 三选一；超分需指定 `resolution`（`1080p|2k|4k`）与 `fps`（`30|60`）；`urls` 支持 1–10 个本地或公网视频。

---

## 6. `video-inspire` & `video-to-text` — 爆款复刻脚本 & 视频转图文
```bash
# 爆款拆解出复刻脚本（resourceUrl 仅接受平台公网分享链接，如抖音链接）
qhkit video-inspire generate '{"resourceUrl":"https://v.douyin.com/xxxx/"}'
qhkit video-inspire status '{"inspireTaskId":276}'     # 返回 videoScript

# 视频转图文笔记（id 与 playVideo 通常来自 video-inspire status 返回）
qhkit video-to-text generate '{"id":276,"playVideo":"https://x/v.mp4"}'
qhkit video-to-text status '{"id":276}'                # data 非空即图文正文
```
- `video-inspire` 产物为**脚本文本**（生成成片可续接 `video` 或 `video-quick`）。
- **专属超时规则**：脚本通常 1 分钟内返回，每 20–30 秒轮询一次；**超过 10 分钟仍为 pending 说明后端已判超时**，切勿按 40 分钟干等，告知用户后重新提交即可。

---

## 7. `storyboard` — 分镜脚本 + 分镜图（两段式）
```bash
# 1. 同步生成分镜脚本（消耗积分，提交前同样须用户确认）
qhkit storyboard script '{"uploadedImages":["./素材/商品图.jpg"],"productName":"保温杯","pointDescription":"316不锈钢·24h保温"}'

# 2. 以脚本全文作为 prompt 生成分镜图（商品图 1–5 张）
qhkit storyboard generate '{"prompt":"<上一步脚本全文>","uploadedImages":["./素材/商品图.jpg"],"viewDirection":"landscape"}'
qhkit storyboard status '{"taskId":"..."}'
```
