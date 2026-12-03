# The Microwave's Best Excuse

[![make.fun](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488.svg)](https://make.fun/c/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![rank](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/Samot72/u-bussines-alfie-the-microwave-s-best-excuse-d1275488-entry/rank.svg)](https://make.fun/c/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![reward](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/Samot72/u-bussines-alfie-the-microwave-s-best-excuse-d1275488-entry/reward.svg)](https://make.fun/c/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)

Entry for the [make.fun](https://make.fun/c/u-bussines-alfie-the-microwave-s-best-excuse-d1275488) competition **"The Microwave's Best Excuse"** — one line, at most 280 characters: the excuse the microwave offers when the food comes out cold but the plate has been turning the whole time.

## The entry

> Look, the magnetron quit and I never learned to cook — I'm a merry-go-round with a light bulb, and I've been faking the heat since Tuesday.

139 characters, one line. The microwave confesses in its own voice: the part that heats quit, the part that spins never got the memo, and it has been bluffing ever since.

## How it works

`main.ts` (Node 22, no dependencies) holds the single entry line, validates it (1–280 Unicode code points, one line, not empty), writes it byte-exact — no trailing newline — to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), then reads the file back to verify it matches.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-output node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
