---
name: pet-photography-lrc
description: >-
  End-to-end pet photography post-processing workflow for Adobe Lightroom Classic
  using the lightroom-agent MCP server. Use when the user asks to cull pet burst
  shots, rate or flag cat/dog photos, auto-develop RAW pet photos (exposure,
  white balance for black/white fur, denoise), tune pre-initialized Subject and
  Background AI masks, batch-sync presets, or export pet photography sets in
  Lightroom Classic.
---

# Pet Photography Full-Auto Workflow (Lightroom Classic RAW + `lightroom-agent`)

Use this skill whenever helping the user cull, develop, tune AI masks, batch-sync, or export pet photography in Adobe Lightroom Classic via the `lightroom-agent` MCP server.

## Pre-Flight Check

1. Verify `lightroom-agent` is connected (e.g., `get_selected_photos` or `get_catalog_info`).
2. If Lightroom Classic is not responding, remind the user to:
   - Keep Lightroom Classic open in the foreground.
   - Open **File → Plug-in Manager** (`文件 → 增效工具管理器`), select **Lightroom Agent**, and verify **Running: true**.
   - If logs show `Auth failed (token mismatch)`, keep LrC open and refresh/restart the `lightroom-agent` MCP server in Antigravity.
3. Confirm target scope (selected photos, folder, or collection) before batch writes.

## Core Safety Rules

- **Non-destructive only**: Never delete source files. Use flags (`pick` / `reject`), star ratings (`1–5`), and color labels.
- **Sequential Develop calls**: Develop reads/writes run one at a time in Lightroom; batch cleanly and verify read-backs.
- **RAW vs JPG white balance**: On RAW/DNG photos, read live ranges with `describe_develop_keys` and write both `Temperature` and `Tint` together (with `WhiteBalance: "Custom"` or omitted). On non-RAW (JPG/PNG), never pass `Temperature`/`Tint` to `set_develop_settings`.
- **Preserve pet identity & coat color**: Avoid over-smoothing fur or shifting natural coat markings.

---

## Stage 1: Pet Burst Culling — Commercial Delivery Standard (商业宠物摄影交付级选片)

1. For large shoots, export thumbnails via `get_photo_preview_files` and stitch labeled contact sheets to cluster bursts (1–3 s gap) and eliminate obvious rejects first.
2. **Mandatory high-res eye-focus verification**: NEVER award **5 Stars** from small contact-sheet tiles alone. Always inspect every 5-star candidate at `cull` (864 px) or 1:1 `get_photo_detail` to verify razor-sharp eye focus and inspect for background clutter.
3. Evaluate strictly against **commercial pet photography delivery standards**:
   - **Zero tolerance for missed eye focus**: Even a hilarious or adorable expression is rejected if focus lands on the hand, nose, ears, or wrapper instead of the pet's eyes.
   - **Cleanliness & commercial framing**: Penalize intrusive human hands/bodies/pajamas, floor clutter (lens caps, tissues, spare wrappers), distracting bright background objects, or clipped paws/ears.
   - **Multi-pet DoF check**: Flag when shallow depth of field leaves the second pet noticeably out of focus (downgrade from 5★ hero to 4★ social/editorial).
   - **Commercial value**: Prioritize sharp catchlights, natural/appealing expression or product palatability, clean product/brand visibility (for brand shoots), and low retouching overhead.
4. Write results via `set_rating_and_flag`, `set_color_label`, and `set_keywords`:
   - **5 Stars + Pick (商业级主图交付 / Commercial Hero)**: Razor-sharp eye focus + catchlights + strong commercial appeal + clean framing (zero or minimal 10-second edge cleanup).
   - **4 Stars + Pick (社交/种草优质配图 / Strong Editorial)**: Sharp primary pet eyes + strong expression, with minor commercial compromises (e.g., secondary pet OOF, busy background color, or moderate cleanup needed).
   - **3 Stars + Pick (可用备选 / Backup)**: Technically acceptable backup or tighter/less expressive burst frame.
   - **2 Stars + Reject (商业淘汰 / Reject)**: Soft/missed eye focus, motion blur, heavy distractions/clutter (lens caps, messy wrappers, intrusive hands/pajamas), eyes shut, or redundant burst frames.
   - **Purple label (`purple`)**: 4–5★ keepers that require spot/clutter removal (spare wrappers, tissues, food crumbs, leash, tear stains) before final delivery.

---

## Stage 2: RAW Coat-Safe Global Develop (RAW 毛发保护全局调色)

Inspect previews + histogram/EXIF before writing `set_develop_settings`:

- **White Balance (RAW)**: Neutralize indoor yellow/green casts so white fur stays clean white and black fur stays neutral dark (not muddy brown/blue).
- **Black / Dark Fur (黑猫、黑柴、拉布拉多等)**:
  - Lift `Shadows2012` (`+25` to `+45`) to reveal fur separation while keeping `Blacks2012` anchored (`-5` to `-15`) so blacks don't wash out gray.
  - Add subtle `Texture` (`+10` to `+15`); keep `Clarity2012` gentle (`0` to `+6`).
- **White / Light Fur (萨摩耶、比熊、白猫等)**:
  - Pull down `Highlights2012` (`-20` to `-40`) and `Whites2012` (`-5` to `-15`) first to protect highlights.
- **High-ISO Indoor / Action Shots**:
  - Apply `LuminanceSmoothing` (`15`–`30`) or `apply_denoise` when needed, paired with `Sharpness` (`40`–`50`) and `SharpenEdgeMasking` (`30`–`50`) so background stays smooth while fur stays crisp.
- **Foreground Haze / Clutter**:
  - Use moderate `Dehaze` (`+8` to `+16`) for hazy foliage foregrounds; tame distracting background hues (e.g., overly orange wood floors) via `SaturationAdjustment*`.

---

## Stage 3: Auto-Tuning Pre-Initialized AI Masks (`AI_Init_Masks` 全自动蒙版调参)

On Windows, the user imports new RAW photos with the `AI_Init_Masks` preset (which pre-creates empty **Subject** and **Background** AI masks natively in LrC on import).

1. Call `list_masks` on each Picked photo to locate its existing **Subject** mask and **Background** mask IDs.
   - If no masks exist yet on a photo, check `get_mask_write_admission`; if unadmitted (Windows), ask the user to apply `AI_Init_Masks` or sync masks once in LrC.
2. Call `set_mask_adjustments` on the **Subject** mask:
   - Subtle lift on the pet: `local_Exposure` (`+0.10` to `+0.25`), `local_Texture` (`+8` to `+15`), `local_Shadows` (`+10` to `+20` for dark fur) or `local_Highlights` (`-10` to `-20` for white fur).
3. Call `set_mask_adjustments` on the **Background** mask:
   - Separate pet from background: `local_Exposure` (`-0.20` to `-0.45`), `local_Highlights` (`-15` to `-30` if bright distractions exist), `local_Saturation` (`-5` to `-15` for busy indoor/outdoor backgrounds).

---

## Stage 4: Verification & Multi-Channel Export (预览复查与批量导出)

1. Fetch updated previews (`get_photo_previews` or `render_photo` if open in Develop) to visually verify coat detail, color neutrality, and mask blending.
2. Report a concise before/after summary and highlight any purple-labeled photos that need Photoshop retouching.
3. When the user approves, export via `export_photos` using their chosen preset (`list_export_presets`).

---

## Stage 5: Photoshop Commercial Retouching & Cleanup (`photoshop-mcp-imt`)

For **purple-labeled** keepers (or any photo handed off from LrC via **Edit in Photoshop**):

1. **Preserve the pet 100%**: NEVER use Generative Fill or aggressive smoothing on the pet's face, eyes, markings, or coat pattern. Only touch background distractions, floor clutter, and tiny localized blemishes.
2. **Commercial cleanup targets**:
   - Floor/backdrop clutter: spare treat wrappers, tissues, lens caps, studio backdrop paw prints, wrinkles, or stray hairs on seamless paper.
   - Outdoor distractions: leashes, distracting background hands/bags, stray objects at frame edges.
   - Tiny localized blemishes: food crumbs on fur, small chin water drops, minor tear stains/eye gunk (work non-destructively on a new retouch layer).
3. **Sight-check after every edit**: Inspect the post-edit document snapshot to confirm seamless floor/backdrop texture and untouched fur edges.
4. **Commercial delivery export**: Save back to LrC (PSD/TIFF) or export web/social sizes (e.g., 3:4 Xiaohongshu, 1:1, 16:9, full-res sRGB JPEG).
