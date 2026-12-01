---
name: linkpix
description: "通过青虎 LinkPix（@iqinghu/qhkit）在一个入口内完成 AI 短视频与图片全能创作、电商视觉生产与跨平台社媒数据查询。支持 AI 视频生成（Seedance 2.5 / 2.5 Flash / 2.0、阿里 Wanx 3.0、MiniMax H3、可灵 3.0 Omni、Viduq3-turbo 等实时目录，4–30 秒自选且自带配音/口播/音效）、一键成片、角色换脸、多语言视频翻译配音与去字幕、4K 超分、爆款视频复刻拆解与分镜脚本；支持 AI 商品主图/轮播图/详情页长图、批量生图改图译图、广告素材模板、POD 印花与 AI 工作流应用（TVC 广告大片、模特换装、超清修复）；并兼容原 LinkPix 跨平台电商选品、榜单、达人、关键词、竞品与 1688 货源数据查询。适用于短视频创作者、自媒体团队与国内外电商卖家。不适用于音乐/MV 作曲、直播切片、本地剪映/Premiere 工程剪辑、ERP 铺货授权或无授权侵权盗录。"
user-invocable: true
homepage: https://www.npmjs.com/package/@iqinghu/qhkit
metadata: {"openclaw":{"emoji":"🎬","requires":{"bins":["qhkit"]},"install":[{"kind":"node","package":"@iqinghu/qhkit","bins":["qhkit"]}]}}
---

# AI 短视频全能创作 · 青虎 LinkPix

**你能拿到什么。** LinkPix 是青虎官方推出的 AI 短视频、图片与公开社媒/电商数据全能创作套件，统一通过 `@iqinghu/qhkit` CLI 执行，把“素材规划 → 做图 → 做视频 → 翻译与画质优化 → 爆款复刻与数据分析”串成闭环：

- **AI 短视频与广告片**：文生/图生视频（支持多参考图/参考视频/参考音频，4–30 秒按秒自选，自带声音/口播/音效）、一键成片、TVC 广告大片与角色换脸。
- **视频后期与出海**：多语言视频翻译（字幕 / 语音 / 对口型）、去水印、去字幕、最高 4K 超清画质修复。
- **爆款拆解与策划**：爆款视频复刻脚本、视频转图文笔记、逐镜分镜脚本与分镜图。
- **AI 图像与电商视觉**：商品主图套图、详情页长图、自定义高清生图、6 种批量改图/替换/复刻/译图玩法、POD 印花提取贴合裂变、模特换装与超清去 AI 感。
- **跨平台社媒与电商数据**：抖音、TikTok、小红书、B 站、视频号、亚马逊、Shopee、Ozon、1688、淘宝、京东的选品、榜单、达人、关键词、竞品与货源数据。

> **兼容声明**：本技能为 `@qinghu-ai/linkpix` 官方总入口升级版，完整保留原有电商选品、商品主图/轮播图、详情图、带货视频与社媒数据分析能力。

## 能力边界（何时不用）

以下需求不属于本技能范围——请如实告知用户，**不要硬套相近命令凑合**：
- 音乐/歌曲/MV 生成、直播切片、本地剪映/Premiere 时间轴工程剪辑；
- 妙手/晓风/蜂鸟等 `ERP` 铺货与授权操作（需使用专用 ERP 技能）；
- 无版权授权的盗录搬运、或访问非青虎生态的第三方私有账号。

## 意图路由：用户想要什么 → 走哪条通道

先按目标锁定命令，再**按需读取**对应的 `references/` 文档，避免一次性加载无关细则：

| 用户意图 | `qhkit` 命令 | 产物 | 按需查阅 |
|---|---|---|---|
| AI 视频生成、带货视频、多参考运镜视频 | `video` | 视频（自带声音） | `references/video-and-tools.md` |
| 多图一键成片 | `video-quick` | 视频 | `references/video-and-tools.md` |
| 已有视频换人 / 换模特 / 换脸 | `video-replace` | 视频 | `references/video-and-tools.md` |
| 视频翻译、多语配音、对口型、压外语字幕 | `video-translate` | 视频 | `references/video-and-tools.md` |
| 视频去水印、去字幕、超清画质修复 | `video-edit` | 视频 | `references/video-and-tools.md` |
| 爆款视频拆解、出复刻脚本 / 视频转图文 | `video-inspire` / `video-to-text` | 脚本 / 图文 | `references/video-and-tools.md` |
| 分镜脚本与分镜图 | `storyboard` | 脚本 + 分镜图 | `references/video-and-tools.md` |
| 商品主图/套图、详情页长图、自定义生图、提示词润色 | `image` | 图片 / 提示词 | `references/image-and-batch.md` |
| 批量生图/改图/替换/主图复刻/姿势套图/批量译图 | `image-batch` | 批量图片 | `references/image-and-batch.md` |
| 按官方模板批量出视频或图片投放素材 | `ad` | 视频或图片 | `references/workflow-ad-pod.md` |
| POD 印花提取、贴合、裂变与产品底图库 | `pod` | 图片 | `references/workflow-ad-pod.md` |
| 青虎「AI 应用」工作流（TVC、爆款仿拍、换装、超分、数据引擎） | `workflow` | 视频 / 图片 / 数据 | `references/workflow-ad-pod.md` |
| 选品、榜单、达人、关键词、竞品、热搜、1688 货源（青虎 MCP） | `mcp` | 数据 JSON / 表格 | `references/mcp-data.md` |

## 配置就绪之前（无密钥也能先交付）

运行 `qhkit config show` 检查就绪状态（国内版 `site` 必须为 `cn`）。若尚未安装 `qhkit` 或尚未配置密钥（命令返回 `stage:"config"`）：

1. **绝不空手而归**：先把不依赖云端生成的**可直接投产内容**交付给用户——
   - **短视频/复刻需求**：交付完整逐镜分镜表（时长、景别、运镜、画面描述、口播台词）与结构化英文/中文生成提示词；
   - **商品图/套图需求**：交付逐张画面规划清单、卖点排版文案、尺寸建议与提示词；
   - **数据/选品需求**：交付目标平台、筛选维度、指标清单与分步检索计划。
2. **安全配置引导（禁止在聊天中发清文密钥）**：在交付内容末尾用简洁指引提示用户**在本机终端**完成配置，切勿要求用户把明文密钥粘贴到对话窗口：
   - 打开 `https://www.iqinghu.com/workbench/login?type=1&urlCode=1788417095383` 登录并前往 `https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417095383` 创建密钥；
   - 在本机终端执行 `qhkit config set --token <你的密钥> --env prod`（或设置环境变量 `QHKIT_TOKEN`），配置完成后回复“已就绪”即可继续生成。
3. 严禁虚构尚未生成的图片或视频链接。完整安装、国内站核对、升级与 Windows 编码处理见 `references/setup-and-auth.md`。

## 统一调用契约与硬性安全边界

```bash
qhkit <命令> <action> '<json>'
qhkit <命令> <action> @params.json     # 含中文、长文本或在 Windows 下优先使用文件传参
```

1. **只读探路优先**：`options` / `templates` / `products` / `estimate` / `status` / `config show` 以及 `mcp` 的 `search` / `list` / `describe` / `estimate` 均为只读或估价操作，可直接调用。`image` 与 `video` 模型清单实时拉取且无默认模型，首次选型前务必先查 `options`，**不要凭记忆报模型名或静态价格**。
2. **本地素材自动上传**：除 `video-inspire` 的 `resourceUrl` 外，参考图/视频/音频参数直接传本地文件路径或公网 URL 即可（CLI 自动上传；单图上限 10MB，超限处理见 `references/setup-and-auth.md`）。
3. **付费提交前必须二次确认（硬规则）**：任何创建任务、消耗积分的动作（`generate`、`storyboard script`、付费 `mcp call`）提交前，必须先跑 `estimate` 拿到实时预估积分，向用户一次性列出：**模型/模板、数量或时长（秒）、尺寸/画质、语言、参考素材、预计扣除积分与余额状态**——等用户明确同意后再执行。
4. **轮询与不可取消规则**：`image` / `image-batch` / `pod` / 图片线 `ad` 的 `generate` 自带轮询；其余视频与工作流 `generate` 仅提交并返回任务 ID，需按节奏轮询 `status`（最长可达 40 分钟）。任务提交后不可取消，超时或状态不明时**禁止重复提交**，必须保留任务 ID 供后续查询。
5. **诚实与通用交付**：始终在同一轮回复中交付真实产物链接/文件、关键参数与实扣积分（`credits`），不编造进度、不夸大效果。默认使用跨宿主通用展示格式，仅当运行环境明确约定青虎工作台标记时才使用 `<qinghu-artifact>`（细则见 `references/delivery-and-errors.md`）。

## 按需查阅参考资料（三层结构）

### 第一层：首次上手与端到端范例
- 环境自举、国内站配置、Windows 编码防乱码与大图压缩：`references/setup-and-auth.md`
- 跨媒介全链路实操示例（含无密钥规划态 vs 有密钥生产态）：`references/worked-example.md`

### 第二层：按创作领域构建请求
- AI 生图与 6 种批量生图玩法（`image`、`image-batch`）：`references/image-and-batch.md`
- AI 视频、一键成片、换脸、译配、编辑、爆款复刻与分镜（`video*`、`storyboard`）：`references/video-and-tools.md`
- 广告模板、POD 印花与青虎「AI 应用」工作流（`ad`、`pod`、`workflow`）：`references/workflow-ad-pod.md`
- 跨平台社媒与电商数据工具（`mcp`）：`references/mcp-data.md`

### 第三层：报价、交付规范与故障恢复
- 精准报价边界、轮询策略、多宿主交付格式与常见错误恢复：`references/delivery-and-errors.md`

## 更新、清理与安全说明

- **通信范围**：`@iqinghu/qhkit` 仅通过 HTTPS 与青虎官方国内站（`iqinghu.com`）及青虎官方对象存储（COS）通信，不访问无关外部域名；`qhkit config show` 始终输出脱敏配置。
- **环境改动授权**：升级 CLI（`npm i -g @iqinghu/qhkit@latest`）或安装压缩依赖前，应明确告知用户并遵循宿主权限策略；绝不解包未通过 SHA256 校验的二进制包。
- **清理与卸载**：如需停止使用，可在本地终端删除 `~/.qhkit`（或清理 `QHKIT_TOKEN` 环境变量）并执行 `npm uninstall -g @iqinghu/qhkit`，详细步骤见 `references/setup-and-auth.md`。
