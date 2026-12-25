# nb3-prompt-guidebook

Public Agent Skill & LLM Prompt Engineering Guidebook for **Google Nano Banana 3 (`gemini-nano-banana-3`)** image generation, multi-reference chaining, hard-mask in-place editing, and `128x128` 2D pixel-art RPG paperdoll sprite pipelines.

Google Nano Banana 3 (`gemini-nano-banana-3`) 프롬프트 작성 규칙과 4-Part 영문 슬롯 합성을 LLM·에이전트가 안전하게 수행할 수 있도록 정리한 공개 Agent Skill 저장소입니다.

## Install as an Agent Skill

```bash
npx skills add SeongYil/nb3-prompt-guidebook
```

Or clone directly into your local `${SKILLS_DIR}` directory:

```bash
git clone https://github.com/SeongYil/nb3-prompt-guidebook.git "${SKILLS_DIR}/nb3-prompt-guidebook"
```

## Using With Web LLMs (ChatGPT / Claude / Gemini Web)

When using a web LLM without local skill installation:
1. Reference the raw skill file URL:
   `https://raw.githubusercontent.com/SeongYil/nb3-prompt-guidebook/main/SKILL.md`
2. Or click **`프롬프트 가이드 · LLM 패킷`** inside Pixel Studio (`2D_Assets`) to copy a self-contained 0-token **LLM Handoff Packet** that bundles this skill reference, the live verbatim 4-Part NB3 prompt skeleton, active 16-color channel tone mapping, and linter guardrails.
3. Paste the packet (plus any reference illustration) into your preferred LLM, then paste the returned JSON or English prompt straight back into Pixel Studio.

## Repository Layout

- `SKILL.md` - Core Nano Banana 3 mechanics, 6 observable elements, semantic positive framing law, multi-reference chaining (`IMAGE 1..N`), external reference color/part stripping rules, and 4-Part slot synthesis protocol.
- `references/pixel-paperdoll-128-profile.md` - `128x128` paperdoll stage blueprints (Outfit Phase 1/2/3, Modular Parts) and deterministic Pre-Flight Linter (`validate_prompt_craft`) self-check table.
- `LICENSE` - MIT License.
