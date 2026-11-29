# Feasibility check: specialize the free model on Giant Graveyard

You are checking whether this Clash Royale policy model can be finetuned into a Giant Graveyard specialist. This is a read-and-measure job. Do not start a long training run. Report numbers, not opinions.

## What you have

- `standard-free-model.pt` in this repo: a PyTorch zip checkpoint, 104,083,071 bytes, sha256 `517176ed7949297c798b8bb8fd4b786d5758f0609899f2a92ce978139b77b500`. It is a pickle from a third party. Load it only with `torch.load(path, map_location="cpu", weights_only=True)`. If that fails, stop and report the error. Do not fall back to an unsafe load.
- The model's code is NOT in this repo. It lives on the Windows laptop (host `felix-windows`, 192.168.50.171, user `123fe`) at
  `C:\Users\123fe\AppData\Local\Clash AI\local-model\code-d69777e67580c1b4\`
  Ask the user to copy that folder to this machine if it is not here yet. Copy only; never change the laptop's copy, a bot is using it.
- The laptop runs it on Python 3.11 with torch 2.15.0+cpu. Match the Python version in a fresh virtual environment.
- Public replay set: https://huggingface.co/datasets/VanguardX101/IL_Replay
- A public repo that may be related: https://github.com/vegetableleaf/ClashAI

## Layout of the code folder

- `console/sf_worker.py`: how the shipped app loads the model and asks it for a move. Best reference for loading.
- `code/latest/src/model_core/nn/`: the network (`sf_net.py`) and the tokenizers.
- `code/latest/src/model_core/train/il_v7.py`: trainer that learns from replays (`train` near line 1476).
- `code/latest/src/model_core/ppo/`: reinforcement-learning trainer (`learner.py`, `config.py`, `buffer.py`).
- `code/latest/src/model_core/engine.py`, `headless.py`, `rl_env.py`: a game simulator in Python (`CoreEnv` near rl_env.py:115).
- `code/latest/src/model_core/native_env.py`: wrapper for a compiled simulator. Its folder `native-v7` holds only one small JSON file, so the binary is probably missing.
- `code/latest/tools/env_adapter.py`: `SeatAdapter`, which turns game state into model input and picks the action.
- `code/latest/data/`: card, object and spawn tables.

## Questions to answer, in this order

1. Does the checkpoint load with `weights_only=True`? Report the top-level keys, the parameter count, and any config stored inside.
2. Can you build the network from the code and load the weights with no missing or unexpected keys?
3. Does the Python simulator run one full battle without the compiled simulator? If yes, report simulated ticks per second on one core. If no, report exactly what is missing.
4. Can the model play both sides of one simulated battle through `SeatAdapter` with a Giant Graveyard deck? Check that every card of the deck exists in `data/card_vocab_v7.json`. Use level 16, which is what the app passes.
5. What format does `il_v7.py` expect for replay data? Does the public replay set match it, or is a converter needed?
6. How many games in the public replay set have Giant and Graveyard in the same deck? Report the count and the share.
7. Run a smoke test only: 50 to 100 training steps of the replay trainer on a small sample, starting from the checkpoint. Report whether loss moves, step time, and memory use. Do the same for the reinforcement-learning trainer only if question 3 passed.
8. From those numbers, estimate hours of GPU time and of simulator time for (a) replay finetuning on Giant Graveyard games, (b) self-play finetuning for 1 million battles. Show the arithmetic.

## Limits

- Do not edit or remove the timed permission check in `console/sf_worker.py` (around lines 300 to 321). It is not needed for this work; load the model through the code under `code/latest` instead.
- Do not unpack, decrypt or patch any locked or scrambled file. If something you need is locked, report it and stop on that branch.
- Do not connect to the vendor's servers, and do not send the weights or code anywhere. This repo is private and stays private.
- Do not run anything against a live game or an emulator.
- No training run longer than 10 minutes.

## Report

Write `REPORT.md` next to this file. Lead with a one-line verdict for each route (replay finetune, self-play finetune): works as shipped, works with listed fixes, or blocked and why. Then the answers to the eight questions with the commands you ran and their output. Mark each claim as measured or guessed.
