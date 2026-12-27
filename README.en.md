# Vision 2027: will you sleep or will you test?

[![Vision 2027 banner](guia/assets/banner-en.jpg)](https://inematds.github.io/vip-club-pro/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Nei Maldaner's letter for 2027: [INEMA.PRO](https://inema.pro) becomes the center, the INEMA.VIP Telegram group keeps being updated, and the invitation is to test. The page has the full letter, December's figure (40.7 billion tokens) and the autonomy ladder from AL1 to AL7.

## 📖 User guide

**https://inematds.github.io/vip-club-pro/guia/en/**

## How much it costs

Reading the page and what is on [INEMA.CLUB](https://inema.club) is free. PRO and the in-person immersions have their own terms, which the letter does not state. The ready-made prompt runs on whatever AI you already have, within your plan limits.

## The three views

| View | Status |
|---|---|
| Roadmap | the [guide](https://inematds.github.io/vip-club-pro/guia/en/) |
| Playbook | none: there is no system to build |
| Kit | none: read-only project |

## The process, from start to finish

1. 🧠 Nei writes the letter.
2. 🧠 The session writes the page body with the images and figures from [40bilhoes](https://github.com/inematds/40bilhoes).
3. ⚙️ `novo-guia.py <repo> --monta` builds the page.
4. 🤖 `--idiomas` translates it into EN and ES with `inema-traduz`.
5. ⚙️ `pronto-para-revisar.py <repo>` checks the standard.
6. 🤖 `revisor.sh --autor claude` reviews it.
7. 🧠 Commit and push; GitHub Pages publishes.
