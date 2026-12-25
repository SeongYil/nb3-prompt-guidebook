# 128x128 Pixel-Art RPG Paperdoll Profile (`nb3-prompt-guidebook`)

Stage-specific slot synthesis blueprints and deterministic linter guardrails for `128x128` 2D RPG paperdoll pipelines (`2D_Assets` / Pixel Studio).

---

## 1. Resolution & Anatomy Craft Rules (`128x128`)

- **Outer Silhouette First:** Thin 1px internal details vanish after `k_centroid` downsampling to `128x128`. Express form through projecting silhouettes (shoulder curve, tapered waist, split coat panels, turned boot cuffs, 2-3px buckles and trim bands).
- **3-Part Cel Volume:** Describe crisp upper-left highlight planes, cool hue-shifted volume shadows, and sharp cast shadows (under collar, under belt, under bust).
- **Female Archetype Bust Readability:** Specify `tailored contoured dual-cup bodice seam with cast under-bust shadow` so chest projection reads cleanly at `128x128`. Never write `bandeau` or `flat chest wrap`.
- **Male Archetype Torso Readability:** Specify `structured fitted vest`, `tailored chest plate`, or `layered belted tunic` (never female garment terms).
- **Head-Lock Safety Cutline (`neck_y - collar_margin_px`):** During Phase 3 `apply-head-lock`, pixels above `neck_y - collar_margin_px` are restored from the locked bald mannequin head. Choose the matching neckline tier:
  - `open_collar` (`collar_margin_px = 0`): crew neck, V-neck, or open collarbone below neck pinch.
  - `stand_collar` (`collar_margin_px = 2`): low mandarin/shirt collar hugging base of neck.
  - `high_collar` (`collar_margin_px = 4`): high upturned collar or gorget framing the lower jawline.

---

## 2. Stage-by-Stage Dynamic Slot Blueprints

### A. Outfit Workshop - Phase 1 (`1:1` Front 3/4 Concept, `thinking_level=MEDIUM`)
- **Auto-Injected:** `ART STYLE PROFILE`, `IMAGE 1` (1-view mannequin), optional `IMAGE 2+` (monochrome structure or fabric ref), 16-color 4-channel Hex contract, and fixed exclusions.
- **What the LLM Must Write in `prompt_en`:**
  1. Garment archetype & silhouette cut (neckline, shoulders/sleeves, upper torso seam, waist cinch/belt, skirt/coat/pants lower silhouette, footwear cuffs).
  2. Explicit 3-channel Color-as-ID surface mapping using the workspace's named tones (`Primary`, `Secondary`, `Neutral`).
  3. 2-3px focal details (chest brooch, double-stitched hem piping, thigh pouch, buckled boot straps).
- **Example (PASS):**
  `Tailored paladin surcoat with low standing collar, sculpted dual-cup bodice seam with cast under-bust shadow, fitted long sleeves with banded cuffs, front-split mid-thigh coat panels over fitted leggings, and knee-high buckled boots. Color blocking assigns crisp silver-white to main surcoat panels, warm gold to chest clasp and double-stitched hem piping, and dark slate charcoal to waist belt, inner leggings, and boots.`

### B. Outfit Workshop - Phase 2 (`4:1` 4-View Turnaround, `thinking_level=HIGH`)
- **Auto-Injected:** `IMAGE 1` (4-view mannequin) + `IMAGE 2` (approved Phase 1 1-view concept).
- **What the LLM Must Write in `prompt_en`:**
  1. Carry `IMAGE 2`'s exact front cut, sleeve length, waist height, and 3-channel color ratio onto side profile and rear 3/4 views.
  2. Specify rear/side closure geometry (vertical back seams, centered rear belt buckle, center-vented rear coattails with dark inner lining, or crossed back waist lacing).
  3. Maintain crisp front-vs-rear leg and boot cuff separation for Phase 3 motion readability.
- **Example (PASS):**
  `Carry IMAGE 2's approved crisp silver-white surcoat silhouette, warm gold hem piping, and dark slate charcoal belt placement faithfully across side and rear views. Rear construction features symmetrical center-vented coattails with dark inner lining, clean vertical back seams, and a centered rear belt buckle.`

### C. Outfit Workshop - Phase 3 (`4:1` Animated Reskin, `thinking_level=HIGH`)
- **Auto-Injected:** `IMAGE 1` (Stage-2 monochrome motion template chunk), `IMAGE 2` (approved 4-view outfit turnaround), optional `IMAGE 3` (Chunk 01 continuity lock), plus `SECONDARY MOTION PHYSICS`.
- **What the LLM Must Write in `prompt_en`:**
  - Keep concise (1 sentence). Do NOT redesign the outfit; `IMAGE 2` already locks it.
  - Specify only motion-specific cloth response (e.g., trailing coattail lag and knee-boot separation for `run`, or subtle chest breathing drape with steady hem weight for `idle`).
- **Example (PASS):**
  `Crisp trailing coattail lag across stride frames with clear front-vs-rear knee boot cuff separation and steady waist belt tracking.`

### D. Modular Parts Workshop (`4:1` In-Context Hard Mask vs `1:1` Detached Native Alpha)
- **In-Context (`hair`, `hat`, `eyes`, `ear`, `tail`, `back_prop`):** Describe only the target modular part seated cleanly over `IMAGE 1`'s locked mannequin. For `hair_split`, describe front bangs/side locks separately from back hair volume.
- **Detached (`weapon`, `shield`):** Request a single centered orthographic/3/4 prop on transparent background with crisp 1px selout, explicit grip handle orientation, and 4-tone cel shading.

---

## 3. Pre-Flight Linter (`validate_prompt_craft`) Self-Check Table

Before returning your final answer, verify every row below passes:

| Linter Code | Cause | Required Fix |
| :--- | :--- | :--- |
| `NON_ASCII` | Hangul or non-ASCII unicode characters inside `prompt_en` | Rewrite strictly in printable ASCII English (`0x20-0x7E`). |
| `EM_DASH_FORBIDDEN` | Typographic em-dash character | Replace with ASCII hyphen `-`. |
| `NEG_DYNAMIC_SLOT` | `no`, `not`, `never`, `without`, `avoid`, `don't`, `cannot` | Reframe positively using observable geometry. |
| `REDUNDANCY_HEX_COLLISION` | `#RRGGBB` hex code inside dynamic slot | Delete hex codes; use named channel tones only. |
| `REDUNDANCY_CRITICAL` | Repeating `#FF00FF`, `upper-left light`, `1px selout`, or fixed exclusions | Delete boilerplate already present in the 4-Part skeleton. |
| `EMPIRICAL_BANDEAU_FORBIDDEN` | `bandeau` or `flat chest wrap` on female archetype | Replace with `contoured dual-cup bodice`. |
| `EMPIRICAL_35HEAD_FORBIDDEN` | `3.5-head` proportion mention | Delete proportion text (`IMAGE 1` locks scale). |
| `PROMPT_SEMANTIC_CONFLICT` | `strapless` + `straps`, or female terms on male base | Keep terminology mutually consistent with archetype gender. |
| `MODULAR_PART_OVERLAP` | `hair`, `hat`, `helmet`, `sword`, `shield`, `wings` inside outfit prompt | Strip modular props so they stay in the Parts Workshop. |
| `MONOCHROME_STAGE_COLOR_CONFLICT` | Color words (`vibrant`, `hue-shifted`, `warm highlights`) on monochrome template stage | Use strictly neutral luminance terms on monochrome template stages. |
