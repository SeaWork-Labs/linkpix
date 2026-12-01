# AI 生图与批量生图玩法（`image` / `image-batch`）

## 1. `image` — AI 生图（`modelLabel` 必填，模型清单实时）

固定产品模式包含 `套图模式` 与 `电商详情图`；自定义生图模型来自线上实时目录，**没有默认模型**。每次选型前先执行 `qhkit image options` 查询当前 `modelLabel` 与 `models`。

| 用户需求 | 模式与模型标签 | 核心入参 |
|---|---|---|
| 使用 GPT Image 2.6 / 智慧模型2.6 做文生图、参考图修图、主图、详情图或海报 | 自定义生图，国内站目录标签 `智慧模型2.6` | `prompt` 必填；有参考图传 `uploadedImages` |
| 一组风格统一的商品主图/轮播图 | `套图模式` | `uploadedImages` 与 `customCopy` 至少一个 |
| 使用系统模板制作电商详情页长图 | `电商详情图` | `uploadedImages` 必填，可选 `themeLabel` |
| 选择其他自定义模型（如 `专图模型`、`智慧模型`、`图片 5.0 Pro` 等） | 从 `models` 实时候选中逐字选用 | `prompt` 必填；有参考图传 `uploadedImages` |

### 关键规则
- **点名模型优先**：用户点名 GPT Image 2.6 / 智慧模型2.6 时，按自定义模式组织提示词与参考图；若目录暂缺或维护中，如实告知由用户改选。未指定时列出实时候选与适用场景供用户选。
- **全部模式均接受参考图**：用户提供了商品图就必须传入 `uploadedImages`（图生图对齐原图细节），切勿只把图片转写成纯文字 prompt，也不要误称某模式不支持参考图。参考图超过 3 张后的加价由 `estimate` 自动计入。
- **`sizePreset` 逐模型独立**：必须带 `modelLabel` 查询 `options`（不带 `modelLabel` 查 `sizePreset` 会报错），不可跨模型套用尺寸标签。
- **1K 与 2K 画质规则**：默认 `1K`。需要 2K 时，选带「2K」的 `sizePreset`（如 `默认 1:1 2K（2048×2048）`）；平台主图尺寸（如 `1:1 商品主图 · Amazon（1600×1600）`）可另传 `"quality":"2K"`。若所选尺寸固定为 1K 却传 `quality:"2K"` 会报错。
- **套图默认 9 张**：`imageCount` 可选 `1/6/7/8/9/10`（缺省 9），确认参数时务必明确张数、画质与 `estimate` 报价。
- **发布平台 `platform`**：套图支持淘宝/抖音/拼多多/1688/京东/Amazon/Shopee/TikTok Shop/Lazada/Temu/Ozon/Wildberries/SHEIN（以 `options` 查 `platform` 为准），用户提到平台就传入以匹配对应构图与排版策略。

### 常用命令
```bash
# 1. 选型速查：实时模型卖点、积分与免费额度
qhkit image options '{"queryParams":["models"]}'

# 2. 查某模型的尺寸与张数枚举（务必带 modelLabel）
qhkit image options '{"queryParams":["sizePreset","imageCount"],"modelLabel":"图片 5.0 Pro"}'

# 3. 提示词润色（不建任务、不扣生图积分）
qhkit image polish '{"uploadedImages":["./素材/商品图.jpg"],"productName":"保温杯","pointDescription":"钛合金内胆 24h 保温"}'

# 4. 实时报价（报积分前必跑）
qhkit image estimate '{"modelLabel":"套图模式","uploadedImages":["./素材/商品图.jpg"],"imageCount":6}'

# 5. 用户确认后提交生成（自带轮询，阻塞到出图并返回 images URL）
qhkit image generate '{"modelLabel":"套图模式","uploadedImages":["./素材/商品图.jpg"],"customCopy":"限时5折","platform":"抖音","imageCount":6}'
qhkit image generate '{"modelLabel":"智慧模型2.6","prompt":"化妆品高端场景图","imageCount":1}'
qhkit image generate '{"modelLabel":"智慧模型","prompt":"军绿色应急收音机电商主图，专业棚拍质感","uploadedImages":["./素材/收音机.jpg"],"imageCount":2}'
qhkit image generate '{"modelLabel":"电商详情图","uploadedImages":["./素材/商品图.jpg"],"themeLabel":"海洋蓝"}'
```

---

## 2. `image-batch` — 6 种批量生图玩法

全部自带轮询（阻塞至出图）。**无 `imageCount` 参数**，出图张数由 prompts / 图片 / 动作条数决定（单批上限 10 张）：

| `mode` | 用途 | 核心入参 | 出图张数 |
|---|---|---|---|
| `批量生图` | 单产品 × 多条提示词，每条出一张 | `prompts[]` + `uploadedImages`（1–10 张必填） | = `prompts` 条数 |
| `批量改图` | 多张图执行同一修改指令（如批量白底图） | `prompt` + `uploadedImages`（1–10 张） | = 图片张数 |
| `批量替换` | 把产品换进多张参考场景图 | `referenceImages` + `productImage`（1 张）+ `productName` | = 参考图张数 |
| `主图复刻` | 复刻爆款主图风格（当前仅 1:1） | `referenceImages` + `productImages`（1–6 张） | = 参考图张数 |
| `姿势套图` | 服装专用：1 张图 × 多组模特动作 | `uploadedImages`（仅 1 张）+ `poseActions[]`（每条 ≤300 字） | = 动作条数 |
| `批量译图` | 翻译商品图上的文字 | `prompt`（**必须写明目标语言**）+ `uploadedImages`（1–10 张） | = 图片张数 |

### 关键规则
- `批量生图` / `批量改图` / `批量替换` / `姿势套图` **必须传 `modelLabel`**（来自 `image options` 的自定义生图家族）及可选 `sizePreset`/`quality`；`主图复刻` 与 `批量译图` 模型固定。
- `批量替换` 的 `referenceImages` 元素可写成对象 `{"url":"...","replaceText":"替换到图中的花瓶位置"}` 指定替换区域；`主图复刻` 可带 `hint` 自定义复刻要求，或整体传 `"removeText":true` 去除参考图文字。
- `批量译图` 按张计费；`姿势套图` 不走免费额度（额外每张 +0.5 积分，以 `estimate` 为准）。

### 常用命令
```bash
qhkit image-batch options '{}'
qhkit image-batch estimate '{"mode":"姿势套图","uploadedImages":["./连衣裙.jpg"],"poseActions":["正面","侧面"]}'
qhkit image-batch generate '{"mode":"批量生图","modelLabel":"智慧模型","prompts":["白底图","户外场景图"],"uploadedImages":["./素材/商品图.jpg"]}'
qhkit image-batch generate '{"mode":"批量改图","modelLabel":"智慧模型","prompt":"统一换成纯白背景","uploadedImages":["./a.jpg","./b.jpg"]}'
qhkit image-batch generate '{"mode":"批量替换","modelLabel":"智慧模型","referenceImages":["./场景1.jpg","./场景2.jpg"],"productImage":"./产品.jpg","productName":"保温杯"}'
qhkit image-batch generate '{"mode":"主图复刻","referenceImages":["./爆款主图.jpg"],"productImages":["./我的产品.jpg"]}'
qhkit image-batch generate '{"mode":"姿势套图","modelLabel":"智慧模型","uploadedImages":["./连衣裙.jpg"],"poseActions":["双手叉腰正面站立","侧身回眸"]}'
qhkit image-batch generate '{"mode":"批量译图","prompt":"翻译成英语","uploadedImages":["./中文主图.jpg"]}'
```
