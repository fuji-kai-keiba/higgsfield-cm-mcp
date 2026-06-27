# Seedance CM Workflow

## Required Inputs

Capture these before generation:

- Brand/service/product name
- Pronunciation guide, if needed
- One-line value proposition
- Target format: `16:9`, `9:16`, or both
- Duration per output
- Number of variants
- Maximum generation budget
- Maximum retries
- Whether AI voice-over is allowed
- Whether on-screen text is allowed
- Whether commercial/public distribution is intended
- Available references: screenshots, logos, product photos, people, UI, packaging, storefront, mood boards

## Recommended Brief Template

```md
# CM Brief
- Product/service:
- Reading/pronunciation:
- Audience:
- Objective:
- CTA:
- Aspect ratio:
- Duration:
- Variants needed:
- Budget ceiling:
- Retry ceiling:
- Voice-over allowed:
- On-screen text allowed:
- Commercial use:
- References available:
- Hard constraints:
- Claims we can support:
```

## Prompt Construction

Split prompt writing into five blocks:

1. **Subject** — what the viewer sees first
2. **Action** — what happens across the clip
3. **Style** — cinematic, playful, premium, chaotic, etc.
4. **Brand lock** — exact brand wording, pronunciation, non-negotiable details
5. **Safety** — no unsupported claims, no unlicensed brand/IP imitation, no impossible product promises

## Good Prompt Skeleton

```txt
Create a {duration}-second commercial video for {product/service}.
Audience: {audience}.
Format: {aspect_ratio}.
Tone: {tone}.

Opening shot: {hook}.
Middle beats: {sequence of actions}.
Ending beat: {brand reveal / CTA}.

Show these exact details:
- {brand text}
- {product details}
- {visual references to preserve}

Voice-over:
{exact narration or "none"}

On-screen text:
{very short text only}

Avoid:
- unsupported claims
- unrelated logos/IP
- distorted hands/faces if a person is central
- unreadable dense text
```

## Variant Strategy

Do not brute-force many near-identical generations.

- Start with 1 strongest concept.
- If needed, branch into at most 2-3 distinct variants:
  - hook-first
  - product-demo-first
  - emotional / lifestyle-first
- Keep a change log of what changed between variants.

## Cost Discipline

Before heavy runs:

1. estimate cost
2. log estimate
3. confirm budget fit
4. run low-count variant set first
5. expand only if one concept is already good

## Delivery Notes Template

```md
# Delivery Notes
- Project:
- Date:
- Model:
- Aspect ratio:
- Duration:
- Audio:
- Prompt files:
- Reference files:
- Job IDs:
- Result URLs:
- Local MP4 paths:
- Known limitations:
- Rights / review reminders:
```

## Common Failure Modes

- Too much on-screen text
- Prompt forgets pronunciation details
- Reference image rights unclear
- Product shape/logo drifts
- Result looks like generic ad, not the requested service
- Variants differ too little to justify extra cost

## Pre-Delivery Check

- File opens
- Duration matches
- Aspect matches
- Brand spelling matches
- Narration text matches brief
- No unsupported claim slipped in
- Rights review reminders included
