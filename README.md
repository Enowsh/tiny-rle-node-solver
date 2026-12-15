[![make.fun bounty](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/Enowsh/tiny-rle-node-solver/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/Enowsh/tiny-rle-node-solver/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard)

# Tiny RLE

Node 22 `main.ts`: reads the sole file in `MAKEFUN_INPUT_DIR` (default `/input`), drops the `T` line, regex-replaces each run `(.)\1*` with length+letter (newlines break runs), writes `<id>.out` to `MAKEFUN_OUTPUT_DIR` (default `/output`); `umask(0)` keeps output world-readable.
