---
name: nb3-prompt-guidebook
description: Agent skill and LLM prompt engineering guidebook for Google Nano Banana 3 (gemini-nano-banana-3) image generation, multi-reference chaining, hard-mask in-place editing, layer decomposition, and 2D pixel-art RPG paperdoll sprite pipelines. Use when an LLM needs to translate user intent or reference images into a linter-safe, positive-framed English dynamic prompt slot for Nano Banana 3.
---

# Nano Banana 3 Prompt Guidebook (`nb3-prompt-guidebook`)

Authoritative prompt-synthesis playbook for **Google Nano Banana 3 (`gemini-nano-banana-3`)** image generation and editing, built for coding agents and external LLMs that synthesize English dynamic prompt slots from user requests and visual references.

> **Core Principle:** Describe observable visual geometry positively, assign exactly one job per `IMAGE` reference, read the pipeline's full auto-injected prompt skeleton before writing, and never duplicate fixed constraints or hex codes.

---

## 1. Official Nano Banana 3 (`gemini-nano-banana-3`) Mechanics

| Capability | Exact Spec & Guidance |
| :--- | :--- |
| **Resolutions & Format** | `1K` (default), `2K` (recommended for 4-panel sheets & sprites), `4K`, `8K` (requires `v1beta`). Request lossless `mime_type="image/png"` on `v1beta` for pixel art and hard edges. |
| **Thinking Level (`thinking_level`)** | `"minimal"` (tight in-place single-region edits, peel-back, static part extraction), `"medium"` (default; 1-view concept design), `"high"` (multi-panel 4-view turnarounds, multi-frame animation strips, layer decomposition). **Never use `"low"`** (returns HTTP 400 on NB3). |
| **Multi-Reference Budget** | Up to 14 reference images total. For strict sprite/paperdoll consistency, chain 1 to 3 primary locked references (`IMAGE 1..3`) with one explicit role each. |
| **Native Alpha & Chroma-Key** | Supports `response_format.background="transparent"` (`v1beta` RGBA PNG) for detached standalone props/weapons, or flat solid `#FF00FF` magenta chroma-key for full-body sheets requiring deterministic downstream flood-fill & hard-mask locking. |
| **Hard-Mask In-Place Editing** | On `v1beta`, pair `reference_type="base_image"` with a matching-dimension lossless PNG `reference_type="mask"` (white `> 127` edits, black preserved). Reinforce locked pixels with `"Change nothing else."` in the fixed block. |
| **Layer Decomposition** | Multi-layer extraction (`thinking_level="high"`, `mime_type="image/png"`, matching source `aspect_ratio`) splits foreground/background planes (e.g. front vs back hair) without re-centering or cropping. |

---

## 2. The 6 Observable Elements & Semantic Positive Framing

Nano Banana 3 responds far better to concrete, observable physical construction than vague style adjectives ("cool", "epic", "detailed"). Build every dynamic description from the 6 observable elements:

1. **Subject & Outer Silhouette:** Concrete garment/object architecture that projects cleanly at target resolution (lapels, pauldrons, waist cinch, flared hem, turned boot cuffs).
2. **Composition / Camera Angle & Grid Layout:** Only specify angle/panel layout when NOT already locked by the pipeline's fixed block.
3. **Action / Pose & Secondary Motion:** For animated strips, specify physical cloth follow-through (trailing coattail lag, pleated hem swing, steady belt buckle tracking) while letting `IMAGE 1` lock limb poses.
4. **Lighting & Shading Ramps:** Express form via 3-part cel volume (crisp upper-left highlight plane, hue-shifted volume shadow, sharp cast shadow under overhangs like collars, belts, or bust).
5. **Medium / Craft Density:** Match feature scale to target resolution (at `128x128`, favor 2-3px readable clusters, double-stitched piping, and chunky buckles over sub-pixel filigree).
6. **Edit Scope & Invariant Lock:** State exactly what changes and preserve untouched anatomy, framing, scale, and background.

### Semantic Positive Framing Law (Zero Negations in Dynamic Slots)

Negative phrasing (`no sleeves`, `without cape`, `avoid black`, `don't add hair`) leaks suppressed tokens into cross-attention and triggers hard pre-flight linter failures (`NEG_DYNAMIC_SLOT`).

| Blocked Negative Phrasing | Safe Positive Rewrite |
| :--- | :--- |
| `no sleeves, no gloves` | `sleeveless tailored armholes showing bare upper arms and bare hands` |
| `without cape or hood` | `clean fitted back panel seams with open collarbones` |
| `avoid flat chest wrap` | `tailored contoured dual-cup bodice seam with cast under-bust shadow` |
| `no armor on legs` | `fitted dark cloth leggings paired with soft cuffed ankle boots` |
| `no cars, empty road` | `deserted sunlit cobblestone street with clear open pavement` |

Leave hard global prohibitions (pure black `#000000`, anti-aliasing, blur, hair/hats/weapons, VFX) strictly inside the pipeline's immutable trailing `[FIXED_ENGLISH_BLOCK]`.

---

## 3. Multi-Reference Chaining (`IMAGE 1..N`) & Reference Filtering

Assign **exactly one job per `IMAGE` slot**:
- **`IMAGE 1`**: Locked geometric base, 4-view mannequin turnaround, or monochrome Stage-2 motion template chunk (controls scale, pose, framing, earless bald head, and ground line).
- **`IMAGE 2`**: Approved design lock (1-view outfit concept -> 4-view turnaround, or 4-view turnaround -> Stage-3 animated reskin) OR monochrome garment structure reference.
- **`IMAGE 3`**: Cross-chunk continuity lock (approved `Chunk 01` strip chained into `Chunk 02+` so color distribution, trim placement, and line weight stay identical across chunks).

### External Color Reference Filtering Law (For LLMs)

When a user attaches an external full-color character illustration, game screenshot, or concept sketch to an LLM chat alongside a palette-locked pipeline packet:
1. **Discard Non-Target Elements:** Completely ignore hair, hairstyles, ears, hats, helmets, crowns, facial expressions, weapons, shields, wings, VFX, lighting mood, and backgrounds shown in the illustration.
2. **Discard Original RGB Colors:** Never copy the illustration's original colors (e.g. crimson red, neon teal, pure black) if they lie outside the active workspace palette.
3. **Extract Pure Garment Structure:** Read only collar height, shoulder cut, sleeve shape, bodice/torso paneling, waist belt, skirt/coat split, hemline, and boot silhouette.
4. **Map Surfaces to Named Channel Tones (`Color-as-ID`):** Assign the extracted garment regions explicitly to the pipeline's named channel tones (`Primary` = main cloth/armor, `Secondary` = trim/buckles/piping, `Neutral` = belt/straps/inner layer/boots), leaving exposed skin untouched.

---

## 4. Slot-Based 4-Part Pipeline Synthesis Protocol

When you receive a pipeline **LLM Handoff Packet** (such as from Pixel Studio), follow this exact 4-step procedure:

1. **Read the Full 4-Part Skeleton First:** Inspect the auto-injected `ART STYLE PROFILE`, `REFERENCE IMAGE ROLES`, `ACTIVE WORKSPACE PALETTE CONTRACT` (16 Hex codes), and `[FIXED_ENGLISH_BLOCK]`.
2. **Eliminate Redundancy (`0% Collision`):**
   - Never output `#RRGGBB` hex codes (already injected by `ACTIVE WORKSPACE PALETTE CONTRACT`).
   - Never repeat `#FF00FF` magenta chroma-key, `upper-left light source`, `1px selout`, `128x128`, or fixed exclusion sentences (triggers `REDUNDANCY_CRITICAL`).
3. **Verify Target Constraints Before Emitting:**
   - Pure printable **ASCII English only** (zero non-ASCII characters, zero Hangul, zero em-dash `—`; use `-`).
   - Zero negation words (`no`, `not`, `never`, `without`, `avoid`, `don't`, `do not`, `cannot`, `can't`).
   - Zero forbidden legacy terms (`bandeau`, `flat chest wrap`, `3.5-head`).
   - Zero semantic contradictions (`strapless` paired with `straps`; female garment terms on male archetypes).
   - Zero modular part leaks into outfit prompts (`hair`, `hairstyle`, `ponytail`, `twintails`, `helmet`, `hat`, `hood`, `crown`, `sword`, `blade`, `shield`, `staff`, `bow`, `wings`).
   - Match head-lock collar safety (`open_collar` = `0px`, `stand_collar` = `2px`, `high_collar` = `4px`).
4. **Return Exact Requested Format:** If the packet specifies a JSON schema (e.g. `{ "outfit_id", "label_ko", "neckline", "collar_margin_px", "prompt_en" }`), return **only** that valid JSON block with no extra commentary so the user can paste it directly into the tool.

---

## 5. Additional Reference

For stage-by-stage `128x128` RPG paperdoll slot templates (Base Phase 0/1, Outfit Phase 1/2/3, Modular Parts Phase 3) and the full Pre-Flight Linter `FAIL` self-check table, read [references/pixel-paperdoll-128-profile.md](references/pixel-paperdoll-128-profile.md).
