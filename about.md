# About Wickra Gym

A Gymnasium-compatible, microstructure-aware backtest environment: precompute the dataset to a fixed feature tensor once, and every step() becomes a pure array index.

## What it does

Wickra Gym exposes a Gymnasium-compatible environment over a deterministic backtest. The expensive part — turning candles into features — happens once, up front, into a fixed tensor. Each `step()` then indexes that tensor, so the per-step cost is constant no matter how wide the feature set is.

## Why it exists

Reinforcement learning needs millions of steps. An environment that recomputes indicators inside `step()` spends its budget on arithmetic it already did, and a run that is not deterministic cannot be compared with the one before it.

## Open source

The environment core and a CLI that rolls out a fixed policy are in
[wickra-lib/wickra-gym](https://github.com/wickra-lib/wickra-gym). License:
[MIT](https://github.com/wickra-lib/wickra-gym/blob/main/LICENSE-MIT) or
[Apache-2.0](https://github.com/wickra-lib/wickra-gym/blob/main/LICENSE-APACHE).

## Disclaimer

Reward in the environment is a number computed from replayed candles, not a return.
The [Wickra disclaimer](https://wickra.org/about#disclaimer) applies.
