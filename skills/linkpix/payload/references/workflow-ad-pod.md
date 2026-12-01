# 广告素材模板、POD 印花与青虎「AI 应用」工作流（`ad` / `pod` / `workflow`）

## 1. `ad` — 模板驱动广告素材（视频 / 图片双线）

必须先调 `templates` 获取实时 `templateId` 与约束（运营动态增减，切勿硬编码模板 ID）。CLI 按模板 `materialType`（`AD_VIDEO` / `AD_IMAGE`）自动分流，`modelSkuId` 由服务端决定，无需另选模型。

```bash
qhkit ad templates
qhkit ad estimate '{"templateId":3}'
qhkit ad generate '{"templateId":3,"prompt":"户外工作灯促销广告","uploadedImages":["./素材/商品图.jpg"]}'
qhkit ad status '{"videoTaskId":"..."}'     # 视频线模板（generate 只提交，需轮询）
qhkit ad status '{"batchTaskId":"..."}'     # 图片线模板（generate 自带轮询）
```
- `duration`、`orientation`、生成数量须落在模板允许范围内，越界会在提交前被本地拦截。

---

## 2. `pod` — POD 印花素材（提取 / 贴合 / 裂变）

全部 `generate` 自带轮询（阻塞到返回图片 URL），支持 `images` 1–10 张。

| `mode`（中英文别名皆认） | 用途 | 关键规则 |
|---|---|---|
| `STAMP_EXTRACT`（提取） | 从图片中提取干净印花 | 张数 = `images` 张数，不传 `imageCount` |
| `STAMP_APPLY`（贴合） | 将印花贴合到产品底图 | **必填 `productImages`**（可用 `pod products` 查底图），张数 = `images` 张数 |
| `STAMP_FISSION`（裂变） | 衍生同风格新印花 | `imageCount` 可选 `1/2/4/6/8/10` |

- **单张免费试用额度**：`提取` / `贴合` 仅提交 1 张图时支持传 `"freeTask":true` 免积分提交（用户想低成本试用时优先告知）。

```bash
qhkit pod options '{"queryParams":["mode","quality","imageCount"]}'
qhkit pod products '{}'
qhkit pod estimate '{"mode":"STAMP_FISSION","imageCount":4}'
qhkit pod generate '{"mode":"STAMP_EXTRACT","prompt":"保留主体图案","images":["./素材/印花衫.jpg"]}'
qhkit pod generate '{"mode":"STAMP_APPLY","prompt":"贴合自然","images":["https://x/p.png"],"productImages":["https://x/shirt.jpg"],"positions":["胸前居中"]}'
qhkit pod status '{"taskId":"..."}'
```

---

## 3. `workflow` — 青虎工作台「AI 应用」工作流

覆盖电影质感 TVC 广告大片、爆款视频模仿与仿拍、模特换装高一致性还原、超清修复与去 AI 感、图像去水印、短视频与达人数据引擎等标准化应用。

```bash
qhkit workflow list
qhkit workflow options '{"workflow":"电影质感TVC广告大片"}'
qhkit workflow benefit '{"workflow":"wf_001"}'
qhkit workflow estimate @params.json
qhkit workflow generate @params.json
qhkit workflow status '{"logId":"75141"}'
qhkit workflow stop '{"logId":"75141"}'
```

### 关键注意事项（避免踩坑）
1. **实时查表单字段**：`workflow` 接收应用名 / `code` / `id`（容忍全角半角括号与空格；匹配不到用 `list` 返回的 `code`）。`options` 不传 `workflow` 会返回 `stage:"list"` 目录而非字段表——看到 `stage:"list"` 说明漏传 `workflow`。`fields` 键名必须逐字照抄 `options` 返回的中文字段名（`label`），一律用 `@params.json` 传参。
2. **定时任务边界**：若 `list` / `options` 显示 `supportsSchedule: true`，CLI 仅支持单次提交，定时/周期执行请引导用户在青虎工作台配置。
3. **本地音视频上传**：图片、视频、音频字段（如仿拍类应用的「声音」，实测支持 `.mp3`）均可直接填本地路径，由 CLI 自动上传；若报不支持文件类型则如实请用户提供已上传链接，勿反复重试。
4. **严格字段校验**：单值字段不可传数组，数组字段不可超 `maxCount`，文本不可超 `maxlength`，提交前对照 `options` 的 `isArray` / `maxCount` 核验。
5. **报价特殊分支**：
   - `workflow estimate` 会真实上传本地素材以按时长计价，仅问价时可先传公网 URL 省时；
   - 若 `estimate` 返回 `ok:true` 且无 `credits` 只有 `creditsNotice`，**不是报错**，切勿读作 0 或自编数字，原样转述 `creditsNotice` 即可。
6. **轮询、兜底核对与多形态产物**：
   - `generate` 只提交不阻塞，返回 `logId`，每 15 秒轮询 `status` 至 `stage:"done"`（最长约 40 分钟）。
   - 若返回 `logIdUncertain: true`（按最新任务兜底匹配），拿到 `status` 后必须核对 `createTime` 是否吻合本次提交时间，不符则请用户在工作台「AI 应用 - 任务」核认，**绝不拿历史旧产物充数**。
   - 产物可能分布在 `videos` / `primaryVideo`、`images`、`files`（如数据引擎 xlsx）或 **`texts`**（分析结论/文案，切勿遗漏）；`credits` 为实扣积分，`refundedCredits` 为多退部分。
7. **订阅拦截**：部分工作流为订阅制应用，未订阅且免费次数用完会被拦下，如实转告开通入口，禁止重试。
