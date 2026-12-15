[![make.fun bounty](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/Enowsh/tiny-rle-node-solver/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/Enowsh/tiny-rle-node-solver/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard)

# Tiny RLE

Node 22 `main.ts`: reads the sole file in `MAKEFUN_INPUT_DIR` (default `/input`), drops the `T` line, replaces each maximal run `(.)\1*` with its length plus its letter (newlines break runs, so lines stay separate), and writes `<id>.out` in `MAKEFUN_OUTPUT_DIR` (default `/output`) after `umask(0)` so the output is world-readable.
