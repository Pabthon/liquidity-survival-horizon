# Liquidity Risk — Survival Horizon Simulator

An interactive stress-testing tool for liquidity risk: adjust deposit run-off, wholesale rollover, and contingent drawdown assumptions and watch a liquidity buffer's survival horizon recalculate live.

## What it does

* Lets you adjust four stress assumptions with sliders: the size of the liquidity buffer (HQLA), the retail deposit run-off rate, the share of wholesale funding not rolled over, and a day-1 contingent facility drawdown.
* Projects net daily cash outflows against the buffer over a 30-day horizon and calculates the **survival horizon** — the day the buffer would be exhausted, if at all.
* Renders a cash-flow ladder chart showing the buffer declining day by day, with a marker on the day it crosses zero (if it does).
* Includes three quick presets (Calm / Stressed / Severe) that load a coherent combination of assumptions, which you can then fine-tune by hand.
* Breaks down which driver — retail outflows, wholesale non-rollover, or the contingent drawdown — contributed most to the result.

## Why I built this

I wanted to demonstrate the actual *mechanic* of a survival-horizon stress test — the kind of calculation behind an ILAAP — rather than just describe the concept. The model is deliberately simplified (front-loaded retail run-off, an evenly-spread wholesale assumption, a one-time contingent shock) so that every number on the page is something I can fully explain and defend, rather than a black box. A real ILAAP calibrates these assumptions against historical behaviour, peer benchmarks, and regulatory guidance — this tool is built to show the structure of that exercise, not to replace the calibration work itself.

## Data

All data and assumptions in this tool are **synthetic and illustrative**. No real balance sheet, customer, or company data has been used anywhere.

## Built with

Single self-contained HTML/CSS/JavaScript file — no build step, no dependencies beyond two Google Fonts. Built with assistance from Claude (Anthropic), as a deliberate way of pairing AI-assisted development with domain judgement rather than hiding one behind the other.

