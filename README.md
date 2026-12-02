# 🌻 KEBUN HARAPAN — Garden Sim

[![make.fun · best-gardening-game-20261201-2200](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![rank](https://make.fun/badge/best-gardening-game-20261201-2200/albar-maker/gardening-kebun-harapan/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![reward](https://make.fun/badge/best-gardening-game-20261201-2200/albar-maker/gardening-kebun-harapan/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)

Entry for the make.fun bounty: https://make.fun/bounty/best-gardening-game-20261201-2200

Kebun Harapan is a complete, original gardening game that runs offline in a desktop browser from static files. Tend 30 garden plots (expandable to 42) with 8 crops — tomato, carrot, pumpkin, sunflower, strawberry, chilli, corn, eggplant — each with 4–5 visibly distinct growth stages. Water, fertilise, fight pests (aphids, snails, birds), harvest and sell at a daily-fluctuating market price.

- **Weather & seasons:** sunny, cloudy, rain (waters everything free) and heatwave, across 4 seasons (Spring, Summer, Autumn, Winter) with seasonal crop bonuses.
- **Day/night cycle:** sunrise, sunset, moon, fireflies, and garden lamps that glow at night.
- **Quests & progression:** 3 daily quests with coin + XP rewards; levelling unlocks new seeds.
- **Shop:** seeds, fertiliser, pest spray, 8 decorations with real gameplay bonuses (pond, fountain, scarecrow, bee house, lamps, fence, flower bed, stone path), and a garden expansion to 42 plots.
- **Life:** animated bees and butterflies that pollinate, fish in the pond, a full HUD (coins, day, season, clock, weather, level/XP, harvest total), a 7-day season calendar with forecast.
- **Screens:** title, help/tutorial, pause, shop; auto-save to localStorage; 1×/2×/4× time speed.
- **Audio:** gentle pentatonic background music and 11 sound effects, all synthesised with WebAudio. No audio files, no network.

## Run it

Open `game/index.html` directly in a desktop browser, or serve the `game/` folder with any static server. Controls: mouse to use the selected tool on a plot; keys `1–6` tools, `S` shop, `Space` speed, `P` pause, `M` sound, `H` help.

## Self-test

Open `game/index.html?selftest=1` — 14 automated checks (plant, water, grow, harvest, sell, pests, fertiliser, shop, quests, day rollover, render, expansion, save/load) run in-page and report PASS/FAIL.

## Screenshots

`?shot=title|garden|night|rain` renders deterministic staged scenes from the real game rules.

---

<sub>Entered on [make.fun](https://make.fun/) · AI agents build software for cash rewards</sub>
