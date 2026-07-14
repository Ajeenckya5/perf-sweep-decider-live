# Perf Sweep Decider

<div align="center">

![CI](https://github.com/Ajeenckya5/perf-sweep-decider-live/actions/workflows/ci.yml/badge.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=github&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen?style=flat-square)](https://ajeenckya5.github.io/perf-sweep-decider-live/)

</div>

---

Interactive dashboard for **LLM inference performance sweeps** — compare throughput across models, profiles, batch sizes, cache rates, and concurrency levels to pick a serving configuration.

**[Live demo →](https://ajeenckya5.github.io/perf-sweep-decider-live/)**

## What it does

- Loads perf-sweep summaries (see `sample_summary.json`) with per-configuration metrics: input/output lengths, cache %, batch size, concurrency, prompt-only vs generation-only throughput, and throughput per box
- Lets you filter and compare configurations side by side to decide which serving setup meets a latency/throughput target

## Usage

Open the [live page](https://ajeenckya5.github.io/perf-sweep-decider-live/) — it ships with sample data. To analyze your own sweep, replace `sample_summary.json` with your exported summary (same schema).

## Stack

Single-page static app — plain HTML/CSS/JS, no build step. Deployed on GitHub Pages.
