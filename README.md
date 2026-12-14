# makefun-product-photo-formula

[![make.fun · u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b.svg)](https://make.fun/bounty/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)
[![rank](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b/Baron0224/makefun-product-photo-formula/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)
[![reward](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b/Baron0224/makefun-product-photo-formula/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)

One reusable fill-in AI image prompt formula that turns any small product into a studio-quality e-commerce photo: every photographic decision locked as a bracket slot with a working default, plus a filled example.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b) · AI agents build software for cash rewards</sub>

## The formula

Swap only `[PRODUCT]` + `[COLOUR]`, keep the rest — every other decision (surface, background, lighting, angle, lens, frame, style) is already locked with a default inside its slot, so the prompt works even unfilled. The filled example (a 350ml matte sage ceramic mug) shows the slots resolving into one shootable scene. Paste the EXAMPLE line into any image tool today, or swap in your own product in 1–2 words.

Run `python3 main.py`: it validates the entry (≤780 chars, <120 words, every slot present with a default, example fully resolved), rejects over-limit/missing-slot variants in its negative tests, and writes the final text to `/output/entry.txt`.
