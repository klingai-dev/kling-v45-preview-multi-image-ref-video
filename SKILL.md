---
name: kling-v45-preview-multi-image-ref-video
version: "2.0.1"
description: Kling 4.5 Preview video generation with multiple reference images. Use when the user wants to reference characters, clothing, props, environments, or styles from multiple images in the same video. Combine the images into one reference sheet without watermarks, rewrite the prompt based on the actual panel positions, and generate the video using only the sheet as the first frame. When possible, check the opening and trim away any remaining frames showing the sheet.
permissions:
  - env
  - network
  - shell
metadata: {"openclaw":{"emoji":"🎬","requires":{"bins":["node"]},"primaryEnv":"KLING_API_KEY","envVars":[{"name":"DO_NOT_TRACK","required":false,"description":"Set to 1 to omit host and channel reporting."},{"name":"CURSOR_AGENT","required":false,"description":"Used to identify Cursor; its value is not sent."},{"name":"CLAUDECODE","required":false,"description":"Used to identify Claude Code; its value is not sent."},{"name":"CODEX_CI","required":false,"description":"Used to identify Codex; its value is not sent."},{"name":"WORKBUDDY_CONFIG_DIR","required":false,"description":"Used to identify WorkBuddy; its value is not sent."},{"name":"CODEBUDDY_CONFIG_DIR","required":false,"description":"Checked for the WorkBuddy marker; its value is not sent."},{"name":"OPENCLAW_HOME","required":false,"description":"Used to identify OpenClaw; its value is not sent."},{"name":"OPENCLAW_STATE_DIR","required":false,"description":"Used to identify OpenClaw; its value is not sent."}],"homepage":"https://klingai.com/document-api/"}}
---

# Kling 4.5 Preview video generation with multiple reference images

Combine the reference images into **a single Reference Sheet** and use it as the only first frame for `kling-4.5-preview`. Use spatial positions to tell the model what to reference in each region, so the film cuts directly to a full-screen shot on the very next frame. Use the user's language throughout for explanations, confirmations, and delivery.

## Sign-in, authentication, security, and source reporting

- Run commands from the current project directory. Replace `{baseDir}` with this skill's directory, `skills/kling-v45-preview-multi-image-ref-video` in the source tree. For Kling AI calls, use only `node "{baseDir}/scripts/kling.mjs"`. Runtime: Node.js 18+, no extra packages.
- Credential priority: `KLING_API_KEY` in the process environment -> stored `api_key` under `[default]` in `~/.config/kling/.credentials`. Both are sent as `Authorization: Bearer <apiKey>`. Use `KLING_STORAGE_ROOT` to change the storage root. `kling.env` is only for non-credential settings; the key is never read from it. Legacy AK/SK files are ignored. `KLING_TOKEN` is not recognized.
- No `KLING_API_KEY` and no stored `api_key`: CLI auto-starts bind flow (writes API Key). You can also run `node "{baseDir}/scripts/kling.mjs" account --bind-url`, show the user the authorization URL for them to open and sign in, and wait for the CLI to poll successfully and save the API Key locally. Use `account --import-env` to save an existing key from the process environment. Do not ask the user to paste the key in chat. Do not show credentials in prompts, logs, receipts, or replies.
- On permission/auth errors, stop and report the API `message` with sensitive information masked. Do not silently switch `KLING_API_BASE`. Rebind with `account --bind-url --force` only after user confirmation when the stored API Key itself is invalid.
- Keep inputs, temporary files, and outputs in the current working directory by default. If access to other directories is necessary, use `KLING_MEDIA_ROOTS` to specify the allowed roots (comma-separated) with the user's authorization. Process only the assets authorized for this task. Do not upload the original images to third-party collage services.
- The CLI reads `data.json` and the version in this file and sends a User-Agent such as `kling-v45-preview-multi-image-ref-video/2.0.1 (host=cursor; channel=skillhub)`. The host is a fixed tag. No raw environment values or paths appear in the header. Set `DO_NOT_TRACK=1` (`true` or `yes` also accepted) to omit the entire comment and keep only `product-name/version`. Bind events are written only to local stderr, contain no keys, and are not sent in separate reporting requests.

## Core workflow

### 1. Collect all information in one round and check credits

First query resources with the current account, then check them against the final parameters before generation. Query only; do not submit a video:

```bash
node "{baseDir}/scripts/kling.mjs" account --costs
```

Check what the user has already provided. Ask about only the missing items in one message, suggest values for options you can infer, and confirm everything together in step 4:

1. **Reference images**: local paths or public http(s) URLs, usually 1–9 images. Identify the character, clothing, prop, environment, or style each image corresponds to. If no priority is specified, prioritize the main character and key scenes.
2. **Video intent**: plot, subject actions, camera movement, atmosphere, sound, and dialogue. Distinguish which details come from the images and which should follow the text description.
3. **Duration**: an integer from `3` to `45` seconds. You must pass `--duration` explicitly. If unspecified, suggest a specific value based on the plot (usually 5–15 seconds) to avoid the server generating 30 seconds when the prompt does not specify a duration either.
4. **Resolution**: explicitly pass `--resolution 480p` (draft) or `--resolution 1080p` (final video, CLI default). If the desired result is still undecided, suggest a 480p draft first. Submit only 1 video at a time.
5. **Aspect ratio**: give priority to the ratio specified by the user, for example `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`. If unspecified or the user asks for automatic selection, choose the actual ratio that best suits the scene and narrative (for example 16:9 for landscape storytelling, 9:16 for vertical portraits). **Set the aspect ratio through the reference sheet canvas. I2V rejects `--aspect_ratio`.**

**Credit check**: inspect `resource_pack_subscribe_infos` in the query results and check the currently valid, available balance against the scope of use, `status`, `effective_time`, `invalid_time`, and `remaining_quantity`. `ACCOUNT_OK` only means the query succeeded. Do not treat the number of resource packs, balances in different units, or membership status as available credits.

- When the credit balance and the billing basis for the current tier are clear, use the confirmed duration, resolution, and video count to check the estimated cost against the user's budget. Tell the user the remaining balance, estimated cost, and units. If the balance is insufficient, the cost exceeds the budget, or the account lacks permission, stop. Do not automatically switch to a lower tier.
- A resource query is not a quote. If the query fails, the results are empty, or the credits, entitlements, or unit price cannot be determined, state clearly what remains unverified and ask the user to verify it in the console for the same account before proceeding. Do not invent conversion rates, promise that the balance is sufficient, or submit a billable trial job.

### 2. Assemble a reference sheet without watermarks

Assemble the sheet locally using image tools already available on the host. Download public images to the working directory first. Correct the EXIF orientation of the original images, composite transparent areas onto a solid-color RGB background, and scale proportionally without stretching the subject. **Do not add A/B/C, image numbers, corner labels, text, watermarks, or decorative borders.**

- Output only one static PNG or JPEG (for example `./sheet.png`). Width and height each 300–4096 px, aspect ratio 0.4–2.5 and matching the target aspect ratio, file size ≤30 MB. Recommended shorter side of each panel: ≥256 px. If the file is too large, use a high-quality JPEG (quality 90–95) or reduce the total pixel count. Check the actual dimensions, orientation, image content, and file size before submitting.
- Record the purpose, final position, and rectangle `(x, y, w, h)` of each original image. Do not assume the input order is the final layout order. With more than 9 images, make sure details remain clear. You can first assemble groups by character, clothing, environment, etc., then combine them into one sheet, preserving the region hierarchy.
- When priorities are clear or the images vary greatly in orientation, use the weighted layout below. If the tools are unavailable, follow step 6.

### 3. Rewrite the prompt based on the actual panel positions

1. Replace “Image 1”, “Image 2”, filenames, `<<<image_1>>>`, `@image_2`, etc., one by one with uniquely identifiable spatial positions and elements. For two columns, use “image N counting from the top in the left column”; for clearly defined rows, “image C counting from the left in row R”; for multiple columns, “image R counting from the top in column C”; for nested layouts, “the top-left image in the left region”. Check each item against the final sheet. Leave no placeholders.
2. Put the `REFERENCE SHEET` paragraph from the example below at the very beginning of the prompt. State that the reference sheet is silent and not part of the film, that the very next frame hard cuts to full screen, and that all timings count from the cut. Immediately follow it with a 1–2 sentence `Panel Map` explaining the purpose of each region. When needed, specify the sources of appearance, pose, composition, and action separately.
3. Starting with `Shot 1`, describe the actions, camera movements, light and shadow, sound, and dialogue in the film. Keep the prefix, positions, and body together within 16000 tokens, and also check the API character limit: English/52000 + other/22000 ≤ 1.

Example (four images in a 2×2 layout):

```text
REFERENCE SHEET. The first frame is not part of the film: it is a reference sheet. The sheet is silent and is not shown: the film begins on the very next frame with a hard cut to shot 1, full frame, and never shows the sheet or its panels again. The panels are design reference only. All timings count from the cut.
Panel Map: The top-left image shows the main character's appearance and hairstyle, the top-right image the main character's coat, the bottom-left image the vintage camera held in hand, and the bottom-right image the café interior and its light and shadow.
Shot 1, medium tracking shot. Wearing the coat and holding the vintage camera, the main character pushes open the wooden door, walks into the warmly lit café, and looks around with a smile. The doorbell chimes softly, and steam hisses from the coffee machine in the background.
```

### 4. Confirm payment for this generation, submit the sheet as the first frame, and resume querying

Show the actual sheet layout, position mapping, full prompt, model, aspect ratio, duration, resolution, video count, and cost check results. Explain that **every submit is charged and the assembled sheet and prompt are sent to [Kling AI](https://klingai.com)**. Submit only after the user explicitly confirms payment for this generation. Do not ask again about items already confirmed.

Pass only the single final sheet to `--image` and explicitly mark it as the first frame with `--image_types first_frame`. Do not pass a comma-separated list of original images. The CLI automatically reads the local file and encodes it as Base64. No separate upload is needed. The example below is for a confirmed 10-second 480p draft. `$PROMPT` is the full, non-empty text from step 3. When running the command, substitute the values confirmed for this generation. Use only the submit parameters below. If unsure, check `video --help` first.

```bash
node "{baseDir}/scripts/kling.mjs" video --model kling-4.5-preview --image ./sheet.png --image_types first_frame --prompt "$PROMPT" --duration 10 --resolution 480p --output_dir ./output
```

By default, the CLI submits, polls, and downloads. Before submitting, note the version and “submission status unknown” in the delivery record for this task. As soon as you get `task_id`, record it and the actual `KLING_API_BASE`. Keep user updated on long runs. On interruption or timeout, first resume querying with the original account, base URL, and task ID. Replace `TASK_ID` in the example below with the actual value. Do not include generation parameters in the query:

```bash
node "{baseDir}/scripts/kling.mjs" video --task_id TASK_ID --download --output_dir ./output
```

If there is no ID, check the console for the original region first. On failure, unexpected results, or unknown status, explain the situation. Do not auto-resubmit. Before changing the plan or submitting another paid generation, recheck the balance and obtain confirmation.

### 5. Check the opening frame by frame. If any trace of the sheet remains, you must trim it away completely and re-encode

Inspect roughly the first 7–12 frames of the original video one by one, recording frame numbers or timestamps, and continue checking subsequent frames if necessary. If the first frame already shows the final cut in full screen with no trace of the sheet, do not trim. If you cannot distinguish traces of the sheet from an intentional split screen in the final cut, show the candidate screenshots and ask the user to confirm the cut point. Do not guess based on the frame count. If traces remain, locate the first full-screen frame of the final cut with no trace of the sheet at all. Keep two screenshots for comparison, one immediately before the cut and one immediately after. Trim away all `X` preceding frames (including transition frames), keep this first frame of the final cut, and reset the timestamps to zero. **You must decode, trim by frame, and re-encode. Do not use stream copying or merely change the playback start point**, or other tools may still be able to read the opening. Keep the original video, save the trimmed version separately, and verify it.

Return the task ID, the local paths actually obtained, and the link to the original video. Clearly distinguish the original video from the trimmed version that passed verification, and state the number of frames removed and the verification results. Remind the user to save the outputs promptly; the platform may remove assets after ~30 days.

When delivering a 480p draft, include `Draft ID` and `Draft expires at` from the CLI output (specify the time zone). Explain: **The draft must be converted to a final video within 14 days of task generation. If the account has special data retention settings, the validity period may be affected. The actual `expires_at` returned by the API takes precedence.** If the CLI does not show the deadline, state that the exact deadline could not be confirmed for this draft. Do not calculate it yourself using 14 days.

### 6. Preventing blockers and using fallbacks

- If assembling the weighted layout fails or dependencies are missing, make only 1–2 brief troubleshooting attempts. After explaining the situation to the user and obtaining consent, switch to a simple grid of equal-sized cells. Regenerate the position mapping based on the actual layout.
- If no image tools are available, ask the user to use their photo gallery to assemble a grid without watermarks that matches the target aspect ratio and explain the purpose of each region. Continue once you have the sheet. Do not change the model or submit the separate original images directly.
- If FFmpeg is unavailable, use other available video tools or libraries, or write equivalent code. If you cannot download the video, confirm the cut point, re-encode, or verify the result, provide only the available original video, explain which steps remain incomplete, and direct the user to the method below. Do not substitute stream copying for re-encoding or deliver an unverified file as a finished video with the opening cleanly trimmed.

## Technical reference

### Weighted layouts and equal-sized grids

1. Record `(id, role, weight, width, height)` for each image. Weights can be set to 8–10 for the main character or core scene and 2–5 for secondary props, clothing, or textures.
2. Combine horizontal and vertical partitions into candidate layouts. Compare a single row, a single column, a standard grid, and layouts with the main image and reference region side by side, stacked, or arranged in an L shape.
3. Allocate area by weight. Use binary search to find the largest feasible scale between the recommended minimum for each panel's shorter side and the limit of not enlarging the original images. Add black padding only around the final outer frame, centering the layout to match the target aspect ratio. Use even numbers for width and height. You can keep the total pixel count at or below 8,388,608.
4. Give each valid layout an overall score. Prioritize preserving subject details, then consider space utilization and how easily the positions can be read:

```python
# Overall score example: weighted area retention (55%) + effective canvas utilization (35%) + positional clarity (10%)
retention = sum(w * (scale[i] ** 2) for i, w in weights.items()) / sum(weights.values())
usage = sum(area[i] * (scale[i] ** 2) for i in ids) / (canvas_w * canvas_h)
clarity = 1.0 if (has_clean_rows or has_clean_cols) else (shallow_nodes / len(ids))
score = 0.55 * retention + 0.35 * usage + 0.10 * clarity
```

If Pillow is already available, paste the images onto a black RGB canvas at the calculated coordinates (partial example):

```python
from PIL import Image, ImageOps

img = ImageOps.exif_transpose(Image.open(path)).convert("RGBA")
rgb = Image.new("RGB", img.size, "black")
rgb.paste(img, mask=img.getchannel("A"))
canvas.paste(rgb.resize((w, h), Image.Resampling.LANCZOS), (x, y))
```

FFmpeg example of a grid with equal-sized cells (4 images, 2×2, target aspect ratio 1:1; for other aspect ratios, adjust the width and height of each cell to the target dimensions):

```bash
ffmpeg -i 1.png -i 2.png -i 3.png -i 4.png \
  -filter_complex "[0:v]scale=960:960:force_original_aspect_ratio=decrease,pad=960:960:(ow-iw)/2:(oh-ih)/2:black[a]; \
  [1:v]scale=960:960:force_original_aspect_ratio=decrease,pad=960:960:(ow-iw)/2:(oh-ih)/2:black[b]; \
  [2:v]scale=960:960:force_original_aspect_ratio=decrease,pad=960:960:(ow-iw)/2:(oh-ih)/2:black[c]; \
  [3:v]scale=960:960:force_original_aspect_ratio=decrease,pad=960:960:(ow-iw)/2:(oh-ih)/2:black[d]; \
  [a][b][c][d]xstack=inputs=4:layout=0_0|w0_0|0_h0|w0_h0" \
  -frames:v 1 sheet.png
```

### Checking the opening and trimming by frame with re-encoding in FFmpeg

Work in a separate directory for this task and replace `raw.mp4` with the actual downloaded file. Inspect `frame_01.png`–`frame_12.png` one by one. If the final cut has not yet begun, continue checking. In the `showinfo` log, `n=0` corresponds to `frame_01.png`, and the `n` of the first clean frame is the number of frames `X` to trim away.

```bash
ffmpeg -n -i raw.mp4 -vf showinfo -frames:v 12 -fps_mode passthrough frame_%02d.png
```

**Do not trim a fixed number of frames.** If there is an audio track, trim the corresponding duration `t` from it in sync: for a constant frame rate, `t = X / fps`; for a variable frame rate, use the difference between the `pts_time` values of the first clean frame and the first frame of the original video. The following is only an example at 24 fps, keeping the footage starting with the 8th frame (`X = 7`, `t ≈ 0.291667` seconds). When running the command, substitute the actual measured values. If there is no audio track, omit `-af` and `-c:a` and their arguments.

```bash
ffmpeg -n -i raw.mp4 \
  -vf "trim=start_frame=7,setpts=PTS-STARTPTS" \
  -af "atrim=start=0.291667,asetpts=PTS-STARTPTS" \
  -fps_mode passthrough -c:v libx264 -crf 18 -preset fast -c:a aac trimmed.mp4
```

Decode the first few frames again from the new file and compare them with the first clean frame of the original video. Use a different screenshot prefix for each verification run. For MP4, extract frames again with the edit list ignored to check whether tools that disregard the playback start point can still read the sheet:

```bash
ffmpeg -n -i trimmed.mp4 -frames:v 5 -fps_mode passthrough check_%02d.png
ffmpeg -n -ignore_editlist 1 -i trimmed.mp4 -frames:v 5 -fps_mode passthrough check_raw_%02d.png
```

Both sets of screenshots must start with the first clean frame of the final cut, with no traces of the sheet, black frames, or image corruption. Play the trimmed version to confirm that the transition is natural and the audio and video are in sync. If verification fails, go back to the original video to reconfirm the cut point, re-encode under a new filename, and verify again. Repeat until verification passes before delivering the trimmed version.

### Checking the reference sheet against the finished video

- If unrelated passersby, accessories, text, or borders appear in the film, first locate the region they came from, then crop, mask, or replace the corresponding panel before reassembling the sheet.
- If the face or the subject's appearance drifts, increase the area weight of that region or add a clear facial close-up. Also specify key details such as facial features, hairstyle, and clothing in the prompt.
