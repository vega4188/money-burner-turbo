<div align="center">

<img src="assets/logo.png" alt="Money Burner Turbo logo" width="220">

```text
███╗   ███╗██████╗ ████████╗
████╗ ████║██╔══██╗╚══██╔══╝
██╔████╔██║██████╔╝   ██║
██║╚██╔╝██║██╔══██╗   ██║
██║ ╚═╝ ██║██████╔╝   ██║
╚═╝     ╚═╝╚═════╝    ╚═╝
```

# Money Burner Turbo

### MoneyPrinterTurbo makes faceless slop. This burns the funnel.

[![License: CC0](https://img.shields.io/badge/license-CC0_1.0-black.svg)](LICENSE)
[![Attribution](https://img.shields.io/badge/attribution-not_required-green.svg)](#license)
[![Slop](https://img.shields.io/badge/slop-filtered-red.svg)](#what-it-does)
[![Engagement](https://img.shields.io/badge/engagement-is_fertilizer-orange.svg)](#rules)

An agent skill + filter pack for detecting and muting AI slop: faceless money videos, synthetic voices, stock footage, burned subtitles, guru bait, fake facts, and automated posting pipelines.

No credit required. It is an anti-service service.

</div>

---

## Table of contents

- [What it does](#what-it-does)
- [Install](#install)
- [Use](#use)
- [Slop score](#slop-score)
- [Filters included](#filters-included)
- [Platform cleanup](#platform-cleanup)
- [Rules](#rules)
- [Repository structure](#repository-structure)
- [License](#license)

---

## What it does

MoneyPrinterTurbo pipeline:

```text
topic -> generated script -> TTS voice -> stock footage -> subtitles -> music -> upload -> repeat
```

Congratulations. You invented television for people who hate television.

Money Burner Turbo reverse pipeline:

```text
post/account/feed -> fingerprint -> slop score -> mute words -> regex -> block criteria -> cleaner feed
```

It detects the fingerprints:

- faceless stock footage that has nothing to do with the narration,
- synthetic voice reading like a haunted GPS,
- generic script: hook, list, moral, CTA,
- burned-in subtitles highlighting every word like the viewer is being interrogated,
- recycled topics: money, mindset, facts, horror, history, health,
- engagement bait: “comment X”, “wait for the end”, “nobody talks about this”,
- mass posting cadence,
- no sources, no author, no original footage,
- AI avatar fake expert energy.

Then it turns those fingerprints into filters you can paste.

---

## Install

### Direct install with git clone

```bash
git clone https://github.com/vega4188/money-burner-turbo.git
cd money-burner-turbo
cp -R money-burner-turbo /path/to/your/agent/skills/
```

Examples:

```bash
mkdir -p ~/.muse/skills
cp -R money-burner-turbo ~/.muse/skills/

mkdir -p .agent/skills
cp -R money-burner-turbo .agent/skills/
```

Update later:

```bash
cd money-burner-turbo
git pull
cp -R money-burner-turbo /path/to/your/agent/skills/
```

### Manual install

Copy `money-burner-turbo/` into your agent skills folder, or paste `money-burner-turbo/SKILL.md` into project instructions and keep `filters/` available.

---

## Use

```text
/mbt https://example.com/reel
```

```text
Clean my TikTok feed from faceless AI money videos.
```

```text
Is this account MoneyPrinterTurbo slop?
```

```text
Give me mute words for guru / passive income / dark psychology content in Spanish and English.
```

Output:

1. Verdict and slop score.
2. Fingerprints found.
3. Filters ready to paste.
4. False-positive risks.
5. Next cleanup step per platform.

---

## Slop score

| Signal | Points |
|---|---:|
| Faceless stock footage unrelated to narration | 15 |
| Synthetic / cloned / monotone TTS voice | 15 |
| Generic script: hook, list, moral, CTA | 15 |
| Burned-in subtitles, word-by-word highlight | 10 |
| Recycled topic: money, mindset, facts, horror, history, health | 10 |
| Engagement bait | 10 |
| Mass posting cadence | 10 |
| No sources, no author, no original footage | 10 |
| AI image / AI avatar / fake expert | 5 |

| Score | Verdict |
|---:|---|
| 75-100 | Money-printer pipeline. Block account and fingerprints. |
| 50-74 | Slop. Mute topic/account. |
| 25-49 | Low effort. Watchlist. |
| 0-24 | Probably human or useful. |

One weak signal is not a conviction. Pattern or it did not happen.

---

## Filters included

| File | What it is |
|---|---|
| [`money-burner-turbo/SKILL.md`](money-burner-turbo/SKILL.md) | Triggers, pipeline, score, output rules |
| [`money-burner-turbo/filters/mute-words-es-en.txt`](money-burner-turbo/filters/mute-words-es-en.txt) | Paste-ready mute words in Spanish and English |
| [`money-burner-turbo/filters/regex.txt`](money-burner-turbo/filters/regex.txt) | Regex filters for tools that support them |
| [`money-burner-turbo/filters/platform-playbook.md`](money-burner-turbo/filters/platform-playbook.md) | Cleanup steps by platform |

---

## Platform cleanup

### YouTube
Use “Don't recommend channel”. Search with exclusions. Home feed is guilty until proven useful.

### TikTok / Reels / Shorts
Long-press: Not interested. Hide words. Block template accounts. Do not comment “AI slop”; engagement is fertilizer.

### Facebook
Hide post, hide all from page, unfollow suggested slop. Report only scams, impersonation, fake health/finance claims.

### X / Threads
Mute phrases, mute AI-avatar guru funnels, use search exclusions.

Full playbook: [`money-burner-turbo/filters/platform-playbook.md`](money-burner-turbo/filters/platform-playbook.md)

---

## Rules

- Filter, mute, block. Do not harass.
- Do not comment on slop. Engagement is fertilizer.
- Require pattern before labeling an account automated.
- Separate bad taste from automated slop.
- Protect real creators with whitelist exceptions.
- A filter that blocks real people is just another algorithm with worse branding.

---

## Repository structure

```text
.
├── README.md
├── LICENSE
├── assets/
│   └── logo.png
└── money-burner-turbo/
    ├── SKILL.md
    └── filters/
        ├── mute-words-es-en.txt
        ├── regex.txt
        └── platform-playbook.md
```

---

## License

**CC0 1.0 Universal.**

Copy it, modify it, distribute it, sell work built with it. No attribution required.

See [`LICENSE`](LICENSE).

<div align="center">

---

**Money Burner Turbo**

*Do not feed the printer. Mute the funnel.*

</div>
