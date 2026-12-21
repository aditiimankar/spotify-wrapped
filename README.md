# Spotify Wrapped, rebuilt from public data

I got curious how Spotify Wrapped works, so I rebuilt a small version of it in Python using one listener's public streaming history, and used a free local AI model to write the year-in-music story.

## What I found (2024)

- **28,791 minutes** of listening, about 20 full days
- **Top artist:** John Mayer (1,515 minutes)
- **Top song:** "Why Did It Have To Be Me?" by ABBA (37 plays)
- **Biggest day:** 1 March, with 649 minutes, almost 11 hours
- **Shuffle triples skips:** 20.6% skipped on shuffle vs 6.6% when the listener picked songs

![Top artists](top_artists.png)
![Skips on shuffle](skips_shuffle.png)
![Minutes per month](minutes_per_month.png)
![Skips by hour](skips_by_hour.png)

## How it works

1. **Clean:** load ~150k plays, keep 2024, keep plays of 30 seconds or more
2. **Stats:** top songs, top artists, biggest day, monthly receipts, skip rates
3. **Charts:** matplotlib
4. **AI story:** a local LLM (Llama 3.2 3B via Ollama) writes a Wrapped-style recap

## What I learned about LLMs

When I gave the small local model the raw stats, it got facts wrong. It named ABBA as the top artist and said shuffle was a good idea. The fix was **grounding**: Python builds a short, checked list of facts, and the model only writes the wording. After that, every fact was correct.

## Files

- `Spotify_Wrap.ipynb`: all the code, step by step
- `wrapped_2024.json`: the final stats
- `story_2024_llama.md`: the AI-written story

## Data

Spotify Streaming History from the [Maven Analytics data playground](https://mavenanalytics.io/data-playground/spotify-streaming-history) (public domain). Times are in UTC.

Inspired by Jess Ramos's series on how Spotify Wrapped is built.
