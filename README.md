# nyc ai prompt

the exact prompt we gave 4 ai coding models to build new york city (manhattan, the empire state building, times square, central park, the brooklyn bridge, the statue of liberty) as a voxel city that builds itself.

![one frame from the four-model nyc compare](assets/preview.jpg)

this is not ai video. each strip is real `game.html` that model wrote with three.js, recorded frame by frame.

## quick start

1. make an empty folder and put `PROMPT.md` and `shot.py` in it.
2. paste the contents of `PROMPT.md` into claude code, openai codex, gemini cli, devin, or agy. don't add extra instructions. let it write `game.html`.
3. open `game.html` in a browser, or run the checker the prompt tells the model to use:

```bash
pip install playwright
playwright install chrome
python shot.py 0 6 10 15 20 25 29.9
```

that drops stills into `shots/` at those seconds.

## how the compare was made

every model got the same `PROMPT.md`, byte for byte, in its own empty folder. nobody edited the city's code after.

each model had to expose `window.setTime(t)` so the same time always gives the same picture. we recorded each unedited `game.html` in headless chrome (swiftshader) at 1080×360, 30 fps, 30 seconds (900 frames), by calling `setTime(i/30)` for every frame.

the vertical cut stacks four strips in a 1080×1920 frame with 240px black bars top and bottom. price is that run's real tokens times the lab's published api list rates (including cache reads and writes). time is wall clock from start to finish. if a run has no token log, we leave the price off. we never invent a number.

layout and the idea of publishing the prompt + `shot.py` come from [tinkerwise's city builds guide](https://tinkerwiseai.com/guide-city-builds). this is our run of that format, not their builds.

## this cut

four models from four labs, started on dec 1, 2026 (america/new_york). top to bottom:

| strip | model | lab | time | price |
|---|---|---|---|---|
| 1 | gpt-6-sol-high | openai | 8m 12s | $1.85 |
| 2 | gemini-4-neon-high | google | 22m 25s | $3.36 |
| 3 | kimi-k3-1-pro-max | moonshot ai | 12m 59s | $4.83 |
| 4 | claude-fable-5-2 (high effort) | anthropic | 63m 49s | $18.90 |

prices are api-equivalent from each run's token log × each lab's published list rates that day (per 1M tokens: gpt 6 sol $2 in / $0.20 cached / $10 out; gemini 4 neon $3 / $0.15 / $15; kimi k3.1 pro $2 / $0.20 / $10; claude fable 5.2 $8 in / $0.20 cache read / $16 1-hour cache write / $40 out). they are not a share of a monthly plan.

gpt 6 sol and kimi each got a second try in a fresh empty folder, because the first try ran with a cli sandbox that blocked the browser checker. the strips, times and prices above are the second try only.

## what's in this repo

- `PROMPT.md` — the prompt, unchanged
- `shot.py` — the checker the prompt tells the model to run
- `assets/preview.jpg` — one frame from the compare, at 27s

## about me

i'm ashen. i make ai model compare shorts and other ai videos.

- x: [@ashen_one](https://x.com/ashen_one)
- instagram: [@ASHENONEBOT](https://www.instagram.com/ASHENONEBOT)
- twitch: [ashenonebott](https://www.twitch.tv/ashenonebott)
- tiktok: [@ashenbot](https://www.tiktok.com/@ashenbot)
- clip farm: [clipfarm.com](https://clipfarm.com)

## license

mit. take the prompt, run it, post your city.
