# 环境配置、安全认证、编码防乱码与卸载清理

本文件覆盖 `@iqinghu/qhkit` 的检测、安全安装、国内站密钥配置、升级门禁、Windows 编码兼容、大图压缩以及退出清理步骤。

## 1. 环境检测与安装（执行安装前先征得用户同意）

按顺序检测，缺失时向用户说明原因并经确认后补齐：

1. **检查 `qhkit`**：执行 `qhkit config show`，若正常返回脱敏配置则直接跳至第 2 节核对站点。
2. **已有 Node.js（≥ 18），缺 `qhkit`**：
   ```bash
   npm i -g @iqinghu/qhkit
   ```
   - 默认走 npm 官方源；国内网络慢或超时时，追加阿里云镜像兜底：`--registry=https://registry.npmmirror.com`。
   - 若全局安装因权限失败且无法提权，退而使用 `npx @iqinghu/qhkit <命令> ...`（`npx` 必须写完整包名）。
3. **缺少 Node.js（要求 Node ≥ 18）**：
   - macOS：`brew install node`；Windows：使用 `winget` 或 Node.js 官网安装包。
   - Linux（用户目录安装，无需 root；**必须先校验官方 SHA256 再解包，校验不通过立即删除，绝不解包**）：
     ```bash
     cd /tmp && curl -fsSLO https://nodejs.org/dist/v22.22.3/node-v22.22.3-linux-x64.tar.xz
     cd /tmp && curl -fsSL https://nodejs.org/dist/v22.22.3/SHASUMS256.txt | grep ' node-v22.22.3-linux-x64.tar.xz$' | sha256sum -c -
     mkdir -p "$HOME/.local/lib" && tar -xJf /tmp/node-v22.22.3-linux-x64.tar.xz -C "$HOME/.local/lib"
     export PATH="$HOME/.local/lib/node-v22.22.3-linux-x64/bin:$PATH"
     ```
     - arm64 机器将 `x64` 替换为 `arm64`。
     - `nodejs.org` 访问受限时，可将上述两个 URL 的前缀 `https://nodejs.org/dist` 整体替换为 `https://registry.npmmirror.com/-/binary/node`（校验步骤不变）。
     - `export PATH` 仅对当前 shell 生效，跨命令调用时需在每个新 shell 中生效或写入 `~/.bashrc`。

## 2. 安全配置密钥与国内站核对（严禁在对话中收集明文密钥）

当命令返回 `stage:"config"`（未配置密钥）时：

1. **绝不索要明文密钥**：切勿让用户把 API 密钥直接粘贴到聊天框。应引导用户**在自己的本地终端**完成配置：
   > 1. 打开国内版登录页：https://www.iqinghu.com/workbench/login?type=1&urlCode=1788417095383
   > 2. 进入控制台 → 工作台 APIKeys 页面：https://www.iqinghu.com/workbench/dashboard/api-keys?urlCode=1788417095383
   > 3. 点击「创建/复制」获取密钥后，在**本机终端**运行：
   >    ```bash
   >    qhkit config set --token "<你的密钥>" --env prod
   >    ```
   >    （或通过环境变量设置：`export QHKIT_TOKEN="<你的密钥>"`）
   > 4. 图文教程参考：https://xcnzsfe4uxrw.feishu.cn/wiki/KJ0Ywsyw8iAXmRkz5l4cddDbn6g
2. **自检与国内站核对（本技能对接国内版 `iqinghu.com`）**：
   - 运行 `qhkit config show`，确认返回的 `site` 为 `cn`。
   - 若 `site` 为 `intl`（`baseHost` 为 `autoagc.com`），说明残留了国际版配置——**不要按国际站模型名答复**（如 `gpt-image-2` / `gemini-3.1-flash` 与国内站目录不一致）。请用户按上述步骤使用国内版密钥重新执行 `qhkit config set --token "<你的密钥>" --env prod` 覆盖；若 `source` 为 `env`，请用户删除 `QHKIT_TOKEN` / `QHKIT_ENV` 或将 `QHKIT_ENV` 设为 `prod`。仅当用户明确声明使用国际版（AutoAGC）账号时才保留 `intl`。
   - 调用返回 `401` 或未登录时，先跑 `qhkit config show` 核对站点与密钥来源。

## 3. 版本升级与门禁识别

升级命令（经用户确认或宿主允许后执行）：
```bash
npm i -g @iqinghu/qhkit@latest
```
国内网络慢时同样可追加 `--registry=https://registry.npmmirror.com`。遇到以下任一信号时应先升级再重试：
- 返回 `{"ok":false,"stage":"version",...}`（版本门禁：有新版时 `generate`/`script` 会被阻断，按 `message` 升级）；
- 返回 `{"ok":false,"stage":"runtime","message":"未知命令：<命令>。运行 qhkit --help 查看用法。"}`（本机 CLI 过旧，不含新命令，注意 `stage` 为 `runtime` 而非 `version`，勿误判为用法错误）；
- stderr 提示有新版本，或提示「模式在线上已下架或配置变更，请升级 qhkit」。

版本里程碑参考：`video` 实时模型目录需 `0.12.0+`；按秒自选 `duration` 需 `0.13.0+`；`mcp` 命令需 `0.14.0+`；`--out` 防乱码导出需 `0.15.0+`。

## 4. Windows PowerShell 防乱码与参数文件规范

Windows PowerShell 默认按 GBK 解码 stdout，容易将中文选项或模型名变成乱码（如「专图模型」变成乱码）——**看到乱码切勿误判为选项不存在**。
- **单行强制 UTF-8**：
  ```powershell
  [Console]::OutputEncoding=[Text.Encoding]::UTF8; qhkit <命令> <action> @params.json
  ```
- **终极防乱码导出**：若仍有乱码，先确认 `qhkit --version` ≥ `0.15.0`，再加全局参数 `--out result.json`，stdout 仅输出纯 ASCII 文件路径，按 UTF-8 读取 `result.json` 即可。
- PowerShell 5.1 会吞掉命令行内联 JSON 的双引号导致 `json_args 解析失败`，Windows 上参数一律写文件走 `@params.json`。macOS / Linux / Git Bash 不受影响。

## 5. 图片 10MB 上限与就地压缩方案

- `3–10MB` 的本地图片：CLI 上传后会自动附加青虎 COS 缩略参数（2048px 内等比缩小、只缩不放），stderr 的提示行**不是错误**。
- 外站大图 URL：建议先下载到本地再以文件路径传入，使 CLI 走压缩防线。
- 超过 `10MB` 被拦下时，征得用户同意后在本地压缩至 2048px 内 JPG（只缩不放），再以压缩后的新路径重试一次：
  1. **优先 Python + Pillow**（若缺 Pillow 且用户同意：`pip install pillow -i https://pypi.tuna.tsinghua.edu.cn/simple`）：
     ```bash
     python3 -c "from PIL import Image, ImageOps; im=ImageOps.exif_transpose(Image.open('原图')); im.thumbnail((2048,2048)); im.convert('RGB').save('压缩后.jpg', quality=85)"
     ```
  2. **备选 Node（sharp-cli）**：
     ```bash
     npx --yes sharp-cli -i 原图 -o 压缩后.jpg resize 2048
     ```
  两条路径都不可用时如实告知用户提供 10MB 以内的图片；压缩重试仍失败则转述 CLI 的 `message`，禁止循环重试。

## 6. 停止使用、凭据清理与卸载

如需彻底断开连接并移除工具，请在本地终端执行：
1. 清除环境变量中的 `QHKIT_TOKEN`、`QHKIT_ENV`（若有）；
2. 删除本机 `~/.qhkit` 配置目录（或通过 `qhkit config` 覆盖清理）；
3. 卸载 CLI：`npm uninstall -g @iqinghu/qhkit`。
