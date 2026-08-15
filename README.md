# Windows Helper — Model Assets

Release assets for the [Windows Helper](https://github.com/NorkDorf/WindowsHelper) app.
This repository holds **only** model binaries; the application source is private.

## Why this repo exists

The app downloads its on-device model at runtime. Release assets on a private
repository require authentication that end users do not have, so the assets live
here instead, in a public repo containing nothing else.

## Current release

`model-gemma-3n-e4b-int4-v1` — Gemma 3n E4B (int4), 4,405,655,031 bytes,
split into three parts to stay under GitHub's 2 GiB per-asset limit.

Reassemble with:

```bash
cat gemma-3n-E4B-it-int4.task.part0 \
    gemma-3n-E4B-it-int4.task.part1 \
    gemma-3n-E4B-it-int4.task.part2 > gemma-3n-E4B-it-int4.task
```

Verify: `shasum -a 256` of the assembled file must be
`2b8e9d04bf8c5c50346d248c5e24a7e65102251c94dee6f04d5dce5ce3e6ac4f`.

## License

Model weights are Google's **Gemma 3n**, redistributed under the
[Gemma Terms of Use](https://ai.google.dev/gemma/terms). Use of these weights is
subject to those terms and the Gemma Prohibited Use Policy.
