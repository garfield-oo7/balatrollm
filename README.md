> This is my fork of [coder/balatrollm](https://github.com/coder/balatrollm). The bot, the game loop and the `default` strategy are upstream's work by S1M0N38 and contributors. Apart from this section, `main` matches upstream; my work is on the branches below.

## What this fork adds

BalatroLLM lets a large language model play the card game Balatro through the [BalatroBot](https://github.com/coder/balatrobot) API. I added two things, built with AI coding agents under my direction:

- **Direct OpenAI Responses and Anthropic Messages API support**, with cost estimates and unit tests. Branch [`feat/responses-api`](https://github.com/garfield-oo7/balatrollm/tree/feat/responses-api), proposed upstream in [PR #88](https://github.com/coder/balatrollm/pull/88) (open, not merged).
- **A "mastery" harness for a small model.** It computes hand scores, money and boss effects in code and puts them in the prompt. It started on [`feat/master-strategy`](https://github.com/garfield-oo7/balatrollm/tree/feat/master-strategy); the latest version is [`feat/luna-pass8`](https://github.com/garfield-oo7/balatrollm/tree/feat/luna-pass8).

I tested the harness with `gpt-6-luna` (high reasoning, Red Deck, White Stake) in 1,170 real games over eight passes, at an estimated $65 in API cost. From pass 4 on I wrote the decision rules before each run. Each row below plays both versions on the same game seeds; the score is the final ante, with a win counted as 9.

| Change tested                                                       | Pairs | Mean ante difference (95% CI) | Wins, with vs without |
| ------------------------------------------------------------------- | ----- | ----------------------------- | --------------------- |
| Turn off the harness's advice and automatic actions, keep its facts | 60    | +0.95 (+0.42 to +1.48)        | 6 vs 5                |
| Add a rule book the model writes itself                             | 60    | -0.25 (-0.68 to +0.18)        | 1 vs 5                |
| Add a "play now or discard" odds line, reworked                     | 100   | +0.08 (-0.32 to +0.48)        | 10 vs 14              |
| Add shop money facts                                                | 100   | -0.12 (-0.50 to +0.26)        | 9 vs 9                |

Only the first change had a measurable effect: the model got further when the harness only gave it facts and left the decisions to the model. In the last two passes it won 42 of 400 games.

Related: my [BalatroBench fork](https://github.com/garfield-oo7/balatrobench) has the model comparisons, and [balatro_rl](https://github.com/garfield-oo7/balatro_rl) is my reinforcement learning agent for the same game.

---

<div align="center">
  <h1>BalatroLLM</h1>
  <p align="center">
    <a href="https://github.com/coder/balatrollm/releases">
      <img alt="GitHub release" src="https://img.shields.io/github/v/release/coder/balatrollm?include_prereleases&sort=semver&style=for-the-badge&logo=github"/>
    </a>
    <a href="https://discord.gg/TPn6FYgGPv">
      <img alt="Discord" src="https://img.shields.io/badge/discord-server?style=for-the-badge&logo=discord&logoColor=%23FFFFFF&color=%235865F2"/>
    </a>
  </p>
  <div><img src="./docs/assets/balatrollm.svg" alt="balatrobot" width="170" height="170"></div>
  <p><em>A Balatro bot powered by LLMs</em></p>
</div>

---

BalatroLLM is a bot that uses Large Language Models (LLMs) to play [Balatro](https://www.playbalatro.com/), the popular roguelike poker deck-building game. The bot analyzes game states, makes strategic decisions, and executes actions through the [BalatroBot](https://github.com/coder/balatrobot) API.

## 📚 Documentation

https://coder.github.io/balatrollm/

## 🚀 Related Projects

- [**BalatroBot**](https://github.com/coder/balatrobot): API for developing Balatro bots
- [**BalatroLLM**](https://github.com/coder/balatrollm): Play Balatro with LLMs
- [**BalatroBench**](https://github.com/coder/balatrobench): Benchmark LLMs playing Balatro

<br>

<h3 align="center">
  BalatroBot + BalatroLLM = <a href="https://balatrobench.com/">BalatroBench.com</a>
</h3>

<br>

<img width="3338" height="2649" alt="Main BalatroBench" src="https://github.com/user-attachments/assets/9cb34581-0717-4989-a654-7f378a5e02a5" />

<br>

<img width="3362" height="2649" alt="Run Viewer BalatroBench" src="https://github.com/user-attachments/assets/2cfe97ad-11db-43f2-b25a-296e4d86a12d" />

<br>

<img width="3338" height="2649" alt="Community BalatroBench" src="https://github.com/user-attachments/assets/a42549e8-ea4b-4100-8e45-2b39e1c53c15" />
