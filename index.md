---
layout: home
title: "Wickra Gym — a Gymnasium backtest environment for RL"
titleTemplate: false

hero:
  name: "Wickra Gym "
  text: "O(1) steps. Deterministic rollouts."
  tagline: "A Gymnasium-compatible, microstructure-aware backtest environment: precompute the dataset to a fixed feature tensor once, and every step() becomes a pure array index."
  image:
    src: /wickra-mark.svg
    alt: "Wickra Gym"
    width: 320
    height: 320
  actions:
    - theme: brand
      text: View on GitHub
      link: https://github.com/wickra-lib/wickra-gym
    - theme: alt
      text: How it works
      link: /about

features:
  - icon: ⚡
    title: "Every step is an index"
    details: "The dataset is precomputed once into a fixed feature tensor. After that `step()` does no indicator work at all — it reads a row. Rollout speed stops depending on how many features you asked for."
  - icon: 🔬
    title: "Microstructure-aware"
    details: "The observation is built from the same market structure the rest of the stack reads, not from a bare price series."
  - icon: 🎯
    title: "Deterministic rollouts"
    details: "The same seed and the same spec replay the identical episode, so a training run is reproducible rather than approximately repeatable."
  - icon: 🧩
    title: "495 indicators as features"
    details: "The feature tensor is drawn from the 495 streaming indicators the backtest registry resolves, so a feature set is a list of names rather than code you maintain."
---

<script setup>
const installTabs = [
  { label: 'Python', lang: 'bash', code: 'pip install wickra-gym' },
  { label: 'Node', lang: 'bash', code: 'npm install wickra-gym' },
  { label: 'Rust', lang: 'bash', code: 'cargo add wickra-gym-core' },
  { label: 'WASM', lang: 'bash', code: 'npm install wickra-gym-wasm' },
  { label: 'C', lang: 'bash', code: '# prebuilt header + library from GitHub releases:\n# github.com/wickra-lib/wickra-gym/releases' },
  { label: 'C#', lang: 'bash', code: 'dotnet add package Wickra.Gym' },
  { label: 'Go', lang: 'bash', code: 'go get github.com/wickra-lib/wickra-gym-go' },
  { label: 'Java', lang: 'xml', code: '<!-- Maven Central -->\n<dependency>\n  <groupId>org.wickra</groupId>\n  <artifactId>wickra-gym</artifactId>\n  <version>0.2.3</version>\n</dependency>' },
  { label: 'R', lang: 'r', code: 'install.packages("wickragym", repos = "https://wickra-lib.r-universe.dev")' },
]
</script>

## Install

For reinforcement learning you will most likely want the Python package and its Gymnasium
wrapper; the environment underneath steps the same way from the other nine languages.

<InstallTabs :tabs="installTabs" />

A first episode in each language: [API pages](/api/python).

## Built on the Wickra core

Beside raw price and microstructure fields, the precomputed tensor holds indicators of
[`wickra-core`](https://github.com/wickra-lib/wickra), so an agent observes the values a
[backtest](https://backtest.wickra.org) or a live chart computes from the same candles.

> An agent that earns reward in a replayed market has learned that market, not the next one.
> The [Wickra disclaimer](https://wickra.org/about#disclaimer) applies.
