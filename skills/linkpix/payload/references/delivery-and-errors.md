# 报价规范、轮询策略、多宿主交付格式与故障恢复

## 1. 精准报价规则（硬性）

向用户汇报任何积分消耗（包括提交前确认与日常问价）时，必须遵守：
- `image` / `image-batch` / `video` / `ad` / `pod` / `workflow` **一律先用与 `generate` 完全相同的参数跑 `estimate`**，汇报返回的实时 `credits` 与余额状态 `enough`。
- **绝不引用文档快照或 `options` 里的默认参考价作为报价**（模型折扣、时长、画质、超 3 张参考图加价均以 `estimate` 为准）。
- 若 `enough: false`，提交前提前告知余额不足并暂停。
- `workflow estimate` 返回 `ok: true` 但仅有 `creditsNotice` 无 `credits` 时，属于正常目录价提示，原样转述 `creditsNotice`，切勿读作 `0` 或自行估算。
- `video-quick` 等不支持 `estimate` 的命令，或 `estimate` 临时失败时，如实告知「以实际扣费为准」，绝不编造数字。
- 涉及大文件本地上传的报价提醒：`workflow estimate` 以及带本地参考视频的 `video estimate` 会先上传素材计算准确时长/费用；用户只想粗略问价时可优先使用已有公网 URL。

## 2. 提交前二次确认清单

任何创建任务、消耗积分的动作（`generate`、`storyboard script`、首次付费 `mcp call`）提交前，必须一次性向用户呈现以下要素并等待明确同意：
1. **做什么**：任务类型与选定的模型 / 模板 / 工作流名称；
2. **关键参数**：出图张数或视频时长（秒）、画幅尺寸与画质（1K/2K/4K）、目标语言；
3. **输入素材**：实际使用的参考图 / 参考视频 / 参考音频清单；
4. **预计积分**：`estimate` 返回的实时预估积分与余额是否足够；
5. **不可取消提醒**：如实说明任务提交后不可取消，确认后再发起。

> 只读动作（`options`、`templates`、`products`、`estimate`、`status`、`config show`、`mcp search/list/describe/estimate`）无需确认，可直接调用。

## 3. 轮询节奏与超时策略

| 命令类型 | 提交行为 | 推荐轮询间隔 | 最长等待预期 | 超时/中断处理 |
|---|---|---|---|---|
| `image` / `image-batch` / `pod` / 图片线 `ad` | **自带轮询**（阻塞至出图或超时） | — | 最长约 14 分钟 | 若超时，保留返回的任务 ID 后续查 `status` |
| `video` / `video-quick` / `video-replace` / `video-translate` / `video-edit` / 视频线 `ad` / `storyboard generate` | **只提交**，立即返回 `stage:"pending"` + 任务 ID | 30–60 秒（图片类 15–30 秒） | 最长可达 40 分钟 | 停止轮询不影响后端继续生成；保留任务 ID 告知用户，**禁止重复提交** |
| `workflow` | **只提交**，返回 `logId` | 15 秒 | 最长约 40 分钟 | 若带 `logIdUncertain: true`，必须核对 `createTime` |
| `video-inspire` | **只提交**，返回 `inspireTaskId` | 20–30 秒 | 通常 1 分钟内；**超过 10 分钟视为超时失败** | 超过 10 分钟不再干等，告知用户后重新提交 |

提交后应**立即告知用户**：任务 ID、预计耗时与当前已开始轮询；进度描述以接口真实返回状态为准，不编造完成百分比。

## 4. 跨宿主交付规范（通用优先 + 青虎工作台适配）

1. **同轮完整交付**：生成完成后，必须在**同一轮回复**中交付产物与实扣积分（如「本次实际消耗 X 积分」），不得只回一句「完成了」等用户追问再发产物。
2. **产物字段映射**：图片取 `images`；视频取 `videos` / `primaryVideo`；脚本文本取 `videoScript` / `imageText` / `script`；工作流分析或文件取 `texts` / `files`；实扣积分取 `credits`（多退部分取 `refundedCredits`）。
3. **跨宿主展示格式**：
   - **默认（OpenClaw / Claude Code / Codex / Cursor / 通用终端与聊天环境）**：使用清晰可读的通用格式交付——列出每个产物的简短标题、可访问链接（或本地保存路径）、关键规格（尺寸/时长/语言）以及实扣积分与任务 ID。**不要在未知外部环境强行输出私有 XML 标签，以免渲染成乱码。**
   - **青虎工作台 Web 会话（宿主或工作区 `AGENTS.md` 明确约定 artifact 标签时）**：每个图片/视频产物单独占一行原样输出、不放代码块：
     `<qinghu-artifact type="image" title="简短中文名" url="https://..." />`（视频使用 `type="video"`）。
   - **IM 渠道（飞书 / 微信等）**：按渠道附件规范发送媒体文件，并保留正文参数与实扣说明。

## 5. 常见错误快速恢复

| 错误信号 | 原因与标准恢复动作 |
|---|---|
| `stage:"config"` | 未配置密钥 → 按 `references/setup-and-auth.md` 引导用户本地终端配置，并先交付无密钥规划产物 |
| `401` / 未登录 | 密钥失效或站点误配为 `intl` → 先运行 `qhkit config show` 核对 `site: "cn"` 与密钥来源 |
| `stage:"version"` 或 `stage:"runtime"` 报未知命令 | 本地 `qhkit` 版本过低 → 告知用户升级 `npm i -g @iqinghu/qhkit@latest` 后重试 |
| `stage:"validate"` / 枚举不匹配 | 参数未对齐实时目录 → 重新调用对应 `options`（带 `modelLabel`）或 `mcp describe` 修正后重试 |
| 余额不足 / 内容审核未通过 / 模型维护中 | 原样转述 CLI 返回的中文 `message` 与处理建议，**禁止自动循环重试轰炸** |
| stdout 出现乱码（Windows） | 切 UTF-8 或加 `--out result.json` 读取，见 `references/setup-and-auth.md` |
