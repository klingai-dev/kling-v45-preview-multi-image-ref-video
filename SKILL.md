---
name: kling-v45-preview-multi-image-ref-video
version: "2.0.1"
description: 可灵 4.5 Preview 多图参考生视频。适用于用户希望在同一段视频中参考多张图片里的角色、服装、道具、环境或风格。将多图拼成一张无水印参考图板，按实际方位改写提示词，只用图板作为首帧生成视频；有条件时检查片头并裁掉残留的图板帧。
permissions:
  - env
  - network
  - shell
metadata: {"openclaw":{"emoji":"🎬","requires":{"bins":["node"]},"primaryEnv":"KLING_API_KEY","envVars":[{"name":"DO_NOT_TRACK","required":false,"description":"Set to 1 to omit host and channel reporting."},{"name":"CURSOR_AGENT","required":false,"description":"Used to identify Cursor; its value is not sent."},{"name":"CLAUDECODE","required":false,"description":"Used to identify Claude Code; its value is not sent."},{"name":"CODEX_CI","required":false,"description":"Used to identify Codex; its value is not sent."},{"name":"WORKBUDDY_CONFIG_DIR","required":false,"description":"Used to identify WorkBuddy; its value is not sent."},{"name":"CODEBUDDY_CONFIG_DIR","required":false,"description":"Checked for the WorkBuddy marker; its value is not sent."},{"name":"OPENCLAW_HOME","required":false,"description":"Used to identify OpenClaw; its value is not sent."},{"name":"OPENCLAW_STATE_DIR","required":false,"description":"Used to identify OpenClaw; its value is not sent."}],"homepage":"https://klingai.com/document-api/"}}
---

# 可灵 4.5 Preview 多图参考生视频

只把多张参考图拼成 **一张参考图板（Reference Sheet）**，用它作为 `kling-4.5-preview` 的唯一首帧。用空间方位告诉模型每个区域要参考什么，让正片从下一帧直接切到全屏画面。全程用用户的语言解释、确认和交付。

## 登录鉴权、安全与来源上报

- 在当前项目目录运行命令。`{baseDir}` 替换为本 Skill 目录，源码中为 `skills/kling-v45-preview-multi-image-ref-video`。可灵调用只用 `node "{baseDir}/scripts/kling.mjs"`，需要 Node.js 18+，无需安装 npm 依赖。
- 鉴权优先使用进程 `KLING_API_KEY`，其次是 `~/.config/kling/.credentials` 的 `[default]` 下的 `api_key`，均以 `Authorization: Bearer <apiKey>` 发送。可用 `KLING_STORAGE_ROOT` 更改存储根。`kling.env` 只用于非凭据配置，不从中读取密钥；旧 AK/SK 和 `KLING_TOKEN` 不生效。
- 无凭据时 CLI 自动发起设备绑定。也可运行 `node "{baseDir}/scripts/kling.mjs" account --bind-url`，向用户展示授权链接，由用户打开并登录；等待 CLI 轮询成功并在本地保存 API Key。已有进程密钥可用 `account --import-env` 保存。不要让用户在聊天中粘贴密钥，不在提示词、日志、回执或回复中展示凭据。
- 鉴权或权限失败时停止并报告脱敏后的 API `message`，不擅自切换 `KLING_API_BASE`。只有已保存的密钥失效且用户同意，才用 `account --bind-url --force` 重新绑定。
- 输入、临时文件和输出默认放在当前工作目录内。确需访问其他目录时，经用户授权用 `KLING_MEDIA_ROOTS` 指定允许的根目录（逗号分隔）。只处理本次授权的素材，不将原图上传到第三方拼图服务。
- 由 CLI 读取 `data.json` 和本文件版本，发送形如 `kling-v45-preview-multi-image-ref-video/2.0.1 (host=cursor; channel=skillhub)` 的 User-Agent。宿主只用固定标签，不发送环境变量原值或本地路径。`DO_NOT_TRACK=1`（也接受 `true`、`yes`）使 UA 只保留名称和版本。绑定事件只写本地标准错误流，不含密钥，不另发上报请求。

## 核心工作流

### 1. 一轮收齐信息，核对灵感值

先用当前账号查询资源，生成前按最终参数核对。仅查询不提交视频：

```bash
node "{baseDir}/scripts/kling.mjs" account --costs
```

检查用户已经提供的内容，只对缺失项合并提问，能推断的选项给出建议，在第 4 步一并确认：

1. **参考图**：本地路径或公网 HTTP(S) URL，通常 1–9 张。弄清每张图对应的角色、服装、道具、环境或风格，未指定主次时优先主角与关键场景。
2. **视频意图**：剧情、主体动作、镜头运动、氛围、声音与对白。区分哪些细节来自图，哪些以文字描述为准。
3. **时长**：`3`–`45` 秒整数，必须显式传 `--duration`。未指定时按剧情建议一个具体值（通常 5–15 秒），避免服务端在提示词也未说明时按 30 秒生成。
4. **分辨率**：显式传 `--resolution 480p`（样片）或 `--resolution 1080p`（正片，CLI 默认）。效果未定时建议先出 480p 样片。一次只提交 1 条。
5. **画幅**：优先用户指定的比例，如 `21:9`、`16:9`、`4:3`、`1:1`、`3:4`、`9:16`。未指定或要求自动时，按场景和叙事选最合适的实际比例（如横屏叙事 16:9、竖屏人像 9:16）。**用拼图画布确定画幅，首帧接口不接受 `--aspect_ratio`。**

**灵感值校验**：检查查询结果中的 `resource_pack_subscribe_infos`，按适用范围、`status`、`effective_time`、`invalid_time` 和 `remaining_quantity` 核对当前有效的可用余量。`ACCOUNT_OK` 只表示查询成功。不要把资源包数量、不同计量单位的余量或会员身份当作可用灵感值。

- 有明确的灵感值余额和当前档位计费依据时，按确认的时长、分辨率和条数核对预计消耗与用户预算，向用户说明余量、预计消耗及单位。余额不足、超出预算或无权限时停止，不自动降档。
- 资源查询不是报价。查询失败、结果为空或无法确定灵感值、权益或单价时，明确说明未核实项，请用户在同一账号控制台核实后再继续。不得臆造兑换率、承诺余额足够或提交付费任务试探。

### 2. 拼接无水印参考图板

使用宿主已有的图片工具在本地拼接。公网图片先获取到工作目录。对原图做 EXIF 方向校正，将透明区域合成到纯色 RGB 背景，等比缩放，不拉伸主体。**不得添加 A/B/C、图号、角标、文字、水印或装饰边框。**

- 最终只输出一张静态 PNG 或 JPEG（如 `./sheet.png`）。宽、高各 300–4096 px，宽高比在 0.4–2.5 之间且与目标画幅一致，文件 ≤30 MB。单张子图短边建议 ≥256 px。过大可改用高质量 JPEG（质量 90–95）或降低总像素。提交前实际检查尺寸、方向、画面和文件大小。
- 记录每张原图的用途、最终位置与矩形 `(x, y, w, h)`。不要把输入顺序当作最终排版顺序。超过 9 张时，确保细节仍清晰，可先按角色、服装、环境等分组拼接，再合成一张图板，保留分区层级。
- 主次明显或横竖差异大时使用下方加权布局。工具不可用时按第 6 步处理。

### 3. 按实际方位改写提示词

1. 将「图1」「图2」、文件名、`<<<image_1>>>`、`@image_2` 等逐一换成唯一可辨的空间方位和要素。两列用「左列从上数第 N 张」，清晰多行用「第 R 行从左数第 C 张」，多列用「第 C 列从上数第 R 张」，嵌套用「左侧区域的左上图」。逐项对照最终图板，不留占位符。
2. 在提示词最前面放下例的 `REFERENCE SHEET` 段，说明参考图板无声、不属于正片，下一帧硬切全屏，所有计时从切点开始。紧接 1–2 句 `Panel Map` 说明各区域的用途；需要时分别指定外观、姿势、构图和动作的来源。
3. 从 `Shot 1` 起写正片动作、运镜、光影、声音和对白。前缀、方位和正文一起控制在 16000 tokens 以内，同时按接口字符限制检查：英文字符数 / 52000 + 其他字符数 / 22000 ≤ 1。

示例（四张图按 2×2 排列）：

```text
REFERENCE SHEET. The first frame is not part of the film: it is a reference sheet. The sheet is silent and is not shown: the film begins on the very next frame with a hard cut to shot 1, full frame, and never shows the sheet or its panels again. The panels are design reference only. All timings count from the cut.
Panel Map：左上图为主角外观与发型，右上图为主角的外套，左下图为手持的复古相机，右下图为咖啡馆内景与光影。
Shot 1，中景跟拍。主角身穿该外套，手持复古相机，推开木门走进暖光下的咖啡馆，微笑着环顾四周。门铃轻响，背景里传来咖啡机的蒸汽声。
```

### 4. 单次付费确认，提交图板首帧并续查

展示实际拼图方案、方位映射、完整提示词、模型、画幅、时长、分辨率、条数及费用核对结果。说明**每次生成都计费，拼好的图板和提示词会发送到[可灵 AI](https://klingai.com)**。获得本次明确付费确认后才提交，不重复询问已确认的内容。

`--image` 只传最终一张图板，用 `--image_types first_frame` 明确标为首帧。不要传逗号分隔的原图列表。CLI 自动读取本地文件并编码为 Base64，无需另行上传。下例为已确认的 10 秒、480p 样片；`$PROMPT` 是第 3 步的完整非空文本，实际执行时替换为本次确认值。只用以下提交参数，存疑先查 `video --help`。

```bash
node "{baseDir}/scripts/kling.mjs" video --model kling-4.5-preview --image ./sheet.png --image_types first_frame --prompt "$PROMPT" --duration 10 --resolution 480p --output_dir ./output
```

CLI 默认提交、轮询并下载。提交前在本次交付记录中标明版本和「提交状态不明」，拿到 `task_id` 后立即记下它和实际 `KLING_API_BASE`。耗时较长时同步进度。中断或超时优先沿用原账号、基址和任务 ID 续查；将下例的 `TASK_ID` 换成实际值，查询不带生成参数：

```bash
node "{baseDir}/scripts/kling.mjs" video --task_id TASK_ID --download --output_dir ./output
```

没有 ID 时先核对原区域控制台。失败、结果异常或状态不明时说明情况，不自动重提。变更方案或重新付费生成前，重新核对余量并取得确认。

### 5. 逐帧检查片头，有图板残留必须裁净并重编码

逐帧查看原片开头约 7–12 帧，必要时继续向后检查。首帧已是干净的全屏正片则不裁。否则定位第一帧完全没有图板残影的正片，裁掉此前全部 `X` 帧（含过渡帧），保留这第一帧正片。**必须解码、按帧裁剪并重新编码，不得流拷贝或仅修改播放起点**，以免其他工具仍能读出片头。保留原片，另存并复核裁剪版。

交付任务 ID、实际获得的本地路径和原片链接，明确区分原片与复核通过的裁剪版，注明裁掉的帧数和复核结果。提醒用户及时保存，平台可能在约 30 天后清理素材。

交付 480p 样片时，附上 CLI 输出的 `Draft ID` 和 `Draft expires at`（注明时区）。说明：**样片转正片截止时间是任务生成后 14 天内。如账号有特殊数据留存配置，有效期可能会受影响，以接口实际返回的 `expires_at` 为准。** 若 CLI 未显示截止时间，说明本次未能确认具体截止时间，不自行按 14 天推算。

### 6. 防阻塞与降级

- 加权拼图出错或依赖不足，只轻量排查 1–2 次。向用户说明并征得同意后，改用简单等分网格。重新按实际布局生成方位映射。
- 没有可用图片工具时，请用户用相册拼成符合目标画幅的无水印网格图并说明各区用途。拿到图板后继续，不改模型或直接提交分散原图。
- 无法下载、确认切点、重编码或复核时，只提供可用的原片并说明未完成的步骤，提示用户按下方方法处理。不得用流拷贝替代重编码，也不得把未复核的文件当作已裁净的成片交付。

## 技术参考

### 加权拼接与等分网格

1. 每张图记录 `(id, role, weight, width, height)`。主角或核心场景权重可设 8–10，次要道具、服装或纹理可设 2–5。
2. 用水平、垂直分区组合候选排版，比较单行、单列、标准网格及主图与参考区的左右、上下或 L 形布局。
3. 按权重分配面积，在子图短边建议下限与不放大原图之间二分查找最大可行缩放。只对最终外框按目标比例居中补黑边，宽高取偶数。可将总像素控制在 8,388,608 以内。
4. 对合规布局综合评分，优先保留主体细节，再考虑空间利用率与方位可读性：

```python
# 综合评分参考：加权面积保留率(55%) + 画布有效利用率(35%) + 方位清晰度(10%)
retention = sum(w * (scale[i] ** 2) for i, w in weights.items()) / sum(weights.values())
usage = sum(area[i] * (scale[i] ** 2) for i in ids) / (canvas_w * canvas_h)
clarity = 1.0 if (has_clean_rows or has_clean_cols) else (shallow_nodes / len(ids))
score = 0.55 * retention + 0.35 * usage + 0.10 * clarity
```

若已有 Pillow，按计算好的坐标粘贴到黑色 RGB 画布（局部示例）：

```python
from PIL import Image, ImageOps

img = ImageOps.exif_transpose(Image.open(path)).convert("RGBA")
rgb = Image.new("RGB", img.size, "black")
rgb.paste(img, mask=img.getchannel("A"))
canvas.paste(rgb.resize((w, h), Image.Resampling.LANCZOS), (x, y))
```

FFmpeg 等分网格示例（4 张图，2×2，目标画幅 1:1；其他画幅按目标尺寸调整每格宽高）：

```bash
ffmpeg -i 1.png -i 2.png -i 3.png -i 4.png \
  -filter_complex "[0:v]scale=960:960:force_original_aspect_ratio=decrease,pad=960:960:(ow-iw)/2:(oh-ih)/2:black[a]; \
  [1:v]scale=960:960:force_original_aspect_ratio=decrease,pad=960:960:(ow-iw)/2:(oh-ih)/2:black[b]; \
  [2:v]scale=960:960:force_original_aspect_ratio=decrease,pad=960:960:(ow-iw)/2:(oh-ih)/2:black[c]; \
  [3:v]scale=960:960:force_original_aspect_ratio=decrease,pad=960:960:(ow-iw)/2:(oh-ih)/2:black[d]; \
  [a][b][c][d]xstack=inputs=4:layout=0_0|w0_0|0_h0|w0_h0" \
  -frames:v 1 sheet.png
```

### 片头检查与 FFmpeg 按帧裁剪重编码

在本次任务的独立目录操作，将 `raw.mp4` 替换为实际下载文件。逐帧查看 `frame_01.png`–`frame_12.png`，若尚未切到正片，继续检查。`showinfo` 日志中的 `n=0` 对应 `frame_01.png`，首个干净帧的 `n` 就是要裁掉的帧数 `X`。

```bash
ffmpeg -n -i raw.mp4 -vf showinfo -frames:v 12 -fps_mode passthrough frame_%02d.png
```

**不要固定裁剪帧数。** 有音轨时同步裁去对应时长 `t`：恒定帧率下 `t = X / fps`，可变帧率下用首个干净帧与原片首帧的 `pts_time` 之差。以下仅示范 24 fps、从第 8 帧开始保留（`X = 7`，`t ≈ 0.291667` 秒）。执行时替换为实测值；无音轨时省略 `-af` 和 `-c:a` 及其参数。

```bash
ffmpeg -n -i raw.mp4 \
  -vf "trim=start_frame=7,setpts=PTS-STARTPTS" \
  -af "atrim=start=0.291667,asetpts=PTS-STARTPTS" \
  -fps_mode passthrough -c:v libx264 -crf 18 -preset fast -c:a aac trimmed.mp4
```

从新文件重新解码开头几帧，与原片首个干净帧对照。对 MP4 再忽略编辑列表抽帧，检查不遵循播放起点的工具能否读出图板：

```bash
ffmpeg -n -i trimmed.mp4 -frames:v 5 -fps_mode passthrough check_%02d.png
ffmpeg -n -ignore_editlist 1 -i trimmed.mp4 -frames:v 5 -fps_mode passthrough check_raw_%02d.png
```

两组截图都必须从第一帧干净正片开始，无图板残影、黑帧或花屏。播放裁剪版确认过渡自然、音画同步。若复核失败，回到原片重新确认切点，换用新文件名重编码并复核，直至通过再交付裁剪版。

### 根据成片反查图板

- 正片出现无关路人、饰品、文字或边框时，先定位来源区域，裁切、遮挡或替换对应子图，再拼图。
- 人脸或主体外观漂移时，提高该区域面积权重，或加入清晰面部特写。提示词同时点明五官、发型、服饰等关键特征。
