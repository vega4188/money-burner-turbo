---
name: money-burner-turbo
description: Detects and filters AI slop, faceless money-printer videos, engagement bait, fake guru content, and low-effort automated posts. Builds mute lists, keyword filters, regexes, blocklists, feed-cleaning rules, and slop scores for social platforms. Trigger with /mbt, /money-burner-turbo, or when the user asks to clean a feed, block AI slop, mute trash content, or identify MoneyPrinterTurbo-style videos.
---

# Money Burner Turbo

MoneyPrinterTurbo turns a topic into a faceless short video: generated script, synthetic voice, stock footage, subtitles, background music, upload, repeat.

Money Burner Turbo is the reverse: detect that pipeline, score it, filter it, and keep it out of the user's feed.

Do not generate slop. Burn the distribution path.

## Triggers
- `/mbt <link, screenshot, account, feed, platform>`
- `/money-burner-turbo <...>`
- "clean my feed", "block AI slop", "mute this trash", "is this faceless AI content?"

## Negative triggers
- Normal video editing, scripting, TTS, subtitles, or stock-footage help with no slop/filtering intent.
- Requests to create faceless money videos, engagement bait, or automated spam. Refuse in one line and offer the filter version.

## Pipeline
1. **Identify pipeline.** Script source, voice, footage, subtitles, music, thumbnail, caption, posting cadence.
2. **Score slop 0-100.** Use rubric below. Evidence over vibes.
3. **Extract fingerprints.** Repeated phrases, hooks, voices, fonts, stock clips, hashtags, account naming, upload times, comment bait.
4. **Build filters.** Platform mute words, regex, uBlock-style rules where possible, account blocklist criteria, search exclusions.
5. **Protect signal.** Whitelist exceptions: real creators, primary sources, local businesses, friends, useful tutorials with original footage.
6. **Review false positives.** A filter that blocks real people is just another algorithm with worse branding.

## Slop score
| Signal | Points |
|---|---:|
| Faceless stock footage unrelated to narration | 15 |
| Synthetic / cloned / monotone TTS voice | 15 |
| Generic script: hook, list, moral, CTA | 15 |
| Burned-in subtitles, word-by-word highlight | 10 |
| Recycled topic: money, mindset, facts, horror, history, health | 10 |
| Engagement bait: "comment X", "wait for end", "nobody talks about this" | 10 |
| Mass posting cadence, same format daily | 10 |
| No sources, no author, no original footage | 10 |
| AI image / AI avatar / fake expert | 5 |

- 0-24: probably human or useful.
- 25-49: low effort, watchlist.
- 50-74: slop. Mute topic/account.
- 75-100: money-printer pipeline. Block account and fingerprints.

## Output
1. Verdict and score.
2. Fingerprints found.
3. Filters ready to paste: mute words, regex, search exclusions, account criteria.
4. False-positive risks and whitelist suggestions.
5. Next cleanup step per platform.

## Rules
- Do not harass creators. Filter, mute, block, report only real policy violations.
- Do not label a person AI/scam from one weak signal. Require pattern.
- Separate bad taste from automated slop.
- Prefer boring filters that work over clever filters that nuke the feed.
