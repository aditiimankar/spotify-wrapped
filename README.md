# Spotify Wrapped, rebuilt from public data

I rebuilt a small version of Spotify Wrapped in Python from one listener's public streaming history (~150k plays), then went further: a model that predicts skips, listening modes found by clustering, and a local AI model that writes the year-in-music story, with an automatic fact-check.

## Part 1: The Wrapped (2024)

- **28,791 minutes** of listening, about 20 full days
- **Top artist:** John Mayer (1,515 minutes)
- **Top song:** "Why Did It Have To Be Me?" by ABBA (37 plays)
- **Shuffle triples skips:** 20.6% skipped on shuffle vs 6.6% when the listener picked songs

![Top artists](top_artists.png)
![Skips on shuffle](skips_shuffle.png)
![Minutes per month](minutes_per_month.png)

## Part 2: Predicting skips

- **Skip model:** logistic regression, trained on Jan–Sep and tested on Oct–Dec. **AUC 0.83.**
- **No data leakage:** columns that reveal the answer (`reason_end`, `skipped`, `ms_played`) were left out.
- **Biggest finding: skips come in streaks.** A song that starts right after a skip is far more likely to be skipped too. Songs the listener picked, or that started after the last one finished, are rarely skipped.

![What drives skips](skip_drivers.png)

## Listening modes (k-means, 447 sessions)

| Mode | Length | Skips | Shuffle |
|---|---|---|---|
| Quick shuffle | 17 min | 5% | on |
| Album mode | 59 min | 5% | off |
| Long background | 80 min | 8% | on |
| Hunting mode | 17 min | 52% | on |

![Listening modes](listening_modes.png)

Both methods point the same way: **skipping is a mood, not a song problem.**

## AI story, with checks

1. **Grounding:** a local LLM (Llama 3.2 3B via Ollama) got facts wrong when given raw stats. Once Python prepared a short, checked fact list and the model only wrote the wording, every fact was correct.
2. **Automatic fact-check:** a small regex check flags any number in the story that isn't in the verified facts. It caught the model inventing a year.

## Data quality note

The timestamps are in UTC. The "biggest day" is **1 March** in UTC but **21 February** in US time zones. The listener's real time zone isn't known, so date-based results depend on that choice.

## Files

- `Spotify_Wrap.ipynb`: part 1 (cleaning, stats, charts, AI story, checks)
- `Skip_Model_Spotify_Wrap_2.ipynb`: part 2 (skip model, clustering)
- `wrapped_2024.json`: final stats
- `story_2024_llama.md`: the AI-written story

## Data

Spotify Streaming History from the [Maven Analytics data playground](https://mavenanalytics.io/data-playground/spotify-streaming-history) (public domain).

Inspired by Jess Ramos's series on how Spotify Wrapped is built.
