# Contributing to PhysicsMate

Thanks for taking the time to help. Bug reports, fixes, docs and ideas are all welcome.

## Before you start

- For anything bigger than a small fix, open an issue first so we can agree on the approach before you spend time on it.
- Check the [open issues](https://github.com/jahin-7/PhysicsMate/issues) so you don't duplicate work.
- Found a security problem? Don't open a public issue. Email jahinrashid7@gmail.com instead.

## Setting up

```bash
python -m venv .venv && source .venv/bin/activate
pip install pyyaml bert-score transformers   # verify.py + evaluate.py
```

`grade.py` (LLM-as-a-judge) also needs `openai` or `google-generativeai` and your own API key in the environment. Never commit keys.

Model weights (`.gguf`, adapter `.safetensors`) are too big for GitHub and are ignored on purpose. Get them from Releases if you need to run the models.

## Making a change

1. Fork the repo and create a branch from `main` (for example `fix/short-description`).
2. Keep each PR to one change. Small PRs get reviewed faster.
3. Write commit messages that say what changed and why, in plain words.
4. Update the README or docs if behaviour changes.

## Checks

Run these before opening a PR:

```bash
python verify.py
python stats.py --check
```

## Project rules

- **The train/val/test split is frozen.** Don't change the ids in `data/`. Every reported number depends on them.
- `python verify.py` must still pass. If your change is meant to move a number, update `results.yml` / `stats.yml` and the README together and explain it in the PR.
- Never commit model binaries.
- Licensing is split: dataset changes are CC BY-NC-SA 4.0 (`LICENSE`), code changes are MIT (`LICENSE-CODE`). By opening a PR you agree your contribution goes out under the matching one.

## Pull requests

Fill in the PR template, link the issue it closes (`Closes #12`), and add screenshots for anything visual. I'll review as soon as I can and may ask for changes. That's normal, not a rejection.

By contributing you agree that your work is released under this repository's licence, and that you'll follow the [Code of Conduct](CODE_OF_CONDUCT.md).
