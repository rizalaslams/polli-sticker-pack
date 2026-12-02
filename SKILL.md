---
name: polli-sticker-pack
description: Generate a consistent sticker pack (6-10 captioned square images) from one theme using Pollinations image models. Use when the user asks for stickers for WhatsApp, Telegram, Discord, Slack, an emoji pack, or a reaction set.
---

# Pollinations Sticker Pack

Turn one theme into a ready-to-share sticker pack: a set of square images
with one shared character and one shared art style, plus a caption for each.
Runs entirely through the `polli` CLI (or the plain REST API) and the cheap
Pollinations image models, so a full pack costs a fraction of a cent of the
caller's Pollen.

## When to use

- "make me a sticker pack of X", "stickers for my group chat"
- reaction sets, emoji-pack drafts, team inside-joke packs
- a pack around any mascot or character the user describes

## Workflow

1. **Pin the pack spec** from the user's theme:
   - `character`: one fixed descriptor, e.g. `a chubby orange cat with a
     unibrow` — never paraphrase it between prompts.
   - `style`: one fixed art-style anchor, e.g. `flat vector sticker, thick
     white border, bold outlines, simple pastel background`.
   - `count`: 6 by default, 10 max.
   - `scenes`: one short scene per sticker (moods and actions that fit the
     chat use: asleep, celebrating, confused, pointing at a deadline...).
2. **Build one prompt per sticker** by concatenating exactly:
   `<style>, <character>, <scene>, centered, square`. Reusing the same
   leading tokens is what keeps the pack visually consistent; do not vary
   the style or character wording.
3. **Generate each sticker** (square, small — stickers are displayed tiny):

   ```bash
   polli gen image "<prompt>" \
     --model tongyi-mai/z-image-turbo \
     --width 512 --height 512 \
     --output stickers/01.png
   ```

   The default model is always one with `paid_only: false` on
   `/v1/models`, so free balances work: `tongyi-mai/z-image-turbo`
   (0.004 completion-image-tokens each, roughly a fraction of a Pollen per
   sticker at sticker sizes). Without a logged-in CLI, call the API
   directly:
   `GET https://gen.pollinations.ai/image/<prompt>?model=tongyi-mai/z-image-turbo&width=512&height=512`
   with `Authorization: Bearer <key>` (keys: https://enter.pollinations.ai/keys).
4. **Write `stickers.json`** next to the images:

   ```json
   {
     "pack": "grumpy-office-cat",
     "model": "black-forest-labs/flux-3-image-klein",
     "size": [512, 512],
     "stickers": [
       { "file": "stickers/01.png", "caption": "before coffee" }
     ]
   }
   ```

   Captions go with the images — chat apps show them as titles, and they
   make the pack browsable on disk.
5. **Review the set as a grid** before delivering: delete any sticker where
   the character drifted (wrong colors, extra limbs, style break) and
   regenerate just that one with the same prompt plus `--seed` nudged by 1.

## Consistency rules (the whole trick)

- Identical character and style tokens in every prompt, in the same order.
- One numeric seed for the pack; vary scenes only.
- Same resolution for every sticker.
- If two stickers look like different characters, fix the character phrase
  (more specific, fewer ambiguities: colors, one accessory) — not the seed.

## Cost

The default (`tongyi-mai/z-image-turbo`, `paid_only: false`) bills a
fraction of a Pollen per sticker at 512x512 — a full pack stays under a
single Pollen. Premium or `paid_only: true` models multiply the cost; ask
the user before using them.

## Output

```
<pack-name>/
  stickers/01.png ... NN.png
  stickers.json
```

Hand the folder back and say which apps accept it (Telegram via @Stickers,
Discord by direct upload, WhatsApp via sticker exporters that take PNG
squares).
