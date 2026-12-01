# Model menus

Show a menu before generating anything. The menu is the display layer: it tells the user what each model is good for and what it costs. The model ID stays internal until you build the request.

Show the menu exactly as written below. Do not add, remove, rename, reorder, or translate the entries. Do not build a menu from `list --json` output: the catalog is for lookups, this menu is what the user sees.

Skip the menu only when the user named a model themselves, said "same as last time", or asked for a specific artifact you already produced.

## Images

> 好的，先帮你挑个图片模型～
>
> 1. 🎨 **Nano Banana Pro** — 默认推荐，综合效果最好 — 约 $0.037/张
> 2. ⚡ **Nano Banana 2** — 又快又便宜，出图量大时首选 — 约 $0.020/张
> 3. 📷 **Seedream 5.0 Pro** — 写实照片感强，中文文字最稳 — 约 $0.051/张
> 4. 🤖 **GPT Image 2.6** — 语义理解强，改图最稳，单价最低 — 约 $0.007/张
> 5. 🎭 **Midjourney** — 风格化、艺术质感，仅支持文生图 — 约 $0.051/张
>
> 回个数字就行～ 不选的话我默认用 🎨Nano Banana Pro。

| # | 展示名 | 文生图 | 图生图 | Model ID |
| --- | --- | --- | --- | --- |
| 1 (default) | Nano Banana Pro | yes | yes | `gemini-3-pro` |
| 2 | Nano Banana 2 | yes | yes | `nanobanana-2` |
| 3 | Seedream 5.0 Pro | yes | yes | `seedream-5.0-pro` |
| 4 | GPT Image 2.6 | yes | yes | `gpt-image-2.6` |
| 5 | Midjourney | yes | no | `midjourney` |

When the user picks 5 and supplies a source image, say Midjourney does not edit images and offer 1, 3, or 4 instead. Do not silently swap the model.

## Videos

> 好的，先帮你挑个视频模型～
>
> 1. 🚀 **Seedance 2.0 Fast** — 默认推荐，速度与价格最均衡 — 约 $0.026/秒
> 2. 🌱 **Seedance 2.5** — 效果最强，支持最长时长与多模态参考 — 约 $0.068/秒
> 3. 🎯 **Kling v3.0 Pro** — 人物动作最自然，拍人选它 — 约 $0.017/秒
> 4. 🎬 **Wan 3.0 Prime** — 首尾帧、参考视频、多模态都稳 — 约 $0.047/秒
> 5. 🌊 **MiniMax H3** — 参考图一致性最好 — 约 $0.048/秒
> 6. 🎥 **Google Veo 3.1** — 电影感强，单价最低，仅支持文生视频 — 约 $0.010/秒
> 7. 💰 **Wan 3.0** — 全能但更便宜，适合批量出片 — 约 $0.035/秒
>
> 回个数字就行～ 不选的话我默认用 🚀Seedance 2.0 Fast。

| # | 展示名 | 文生视频 | 图生视频 | 首尾帧 | 参考图/多模态 | Model ID |
| --- | --- | --- | --- | --- | --- | --- |
| 1 (default) | Seedance 2.0 Fast | yes | yes | yes | yes | `seedance-2-0-fast` |
| 2 | Seedance 2.5 | yes | yes | yes | yes | `seedance2-5` |
| 3 | Kling v3.0 Pro | yes | yes | no | no | `official-kling-v3-0-pro` |
| 4 | Wan 3.0 Prime | yes | yes | yes | yes | `wan-3-0-pro` |
| 5 | MiniMax H3 | yes | yes | yes | yes | `minimax-h3` |
| 6 | Google Veo 3.1 | yes | no | no | no | `google-veo3.1` |
| 7 | Wan 3.0 | yes | yes | yes | yes | `wan-3-0` |

When the user picks 6 and supplies an image, say Veo 3.1 is text-to-video only and offer 1, 2, or 3.

## Matching replies

- A number selects that entry.
- A partial name selects the entry: "香蕉" / "banana" → 1, "seedream" / "即梦" / "写实" → 3, "mj" / "悠船" → 5, "可灵" / "kling" → 3, "海螺" / "h3" → 5, "veo" → 6, "seedance" → 1 or 2.
- "随便" / "你选" / "默认" → the default entry.
- "最快的" / "最便宜的" → the cheapest entry that supports the request (image: 4; video: 6, or 1 when an image is supplied).
- "效果最好的" / "质量优先" → 1 (image) or 2 (video).
- "长视频" / "多模态" / "参考视频" → 2 (video).
- "拍人物" / "动作自然" → 3 (video).

Confirm the choice in one short line before spending: "好，用 Kling v3.0 Pro，先报价。"

## Prices in the menu

The amounts above are entry prices at the cheapest published configuration. They are orientation, not a promise. The authoritative number is the account quote from `plan` / `prepare_generation`, which also accounts for resolution, duration and audio. Quote first, then state the real amount.

## Talking about models

Use the display name in conversation. Do not show `gemini-3-pro` or `seedance-2-0-fast` unless the user is a developer asking for the API ID, is reading a task record, or is filing a bug. Never present a model that is not in these two menus as if it were an option; if the user asks for one by name (for example Wan 3.0 Prime's sibling models or Seedream 5.0 Flash), honor it and say it is outside the short menu.
