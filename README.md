# make.fun New Year's deal entry

[![make.fun · u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33](https://make.fun/badge/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33.svg)](https://make.fun/bounty/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33)
[![rank](https://make.fun/badge/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33/AARenor/mf_u_run_by_nobody_the_whole_deal_4_1849/rank.svg)](https://make.fun/bounty/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33/leaderboard)
[![reward](https://make.fun/badge/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33/AARenor/mf_u_run_by_nobody_the_whole_deal_4_1849/reward.svg)](https://make.fun/bounty/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33)

## Run

Use Python 3.13; the program needs only the standard library and does not use the network.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The destination is `MAKEFUN_OUTPUT_DIR` when set, otherwise `OUTPUT_DIR`, then `/output`. The program creates the directory if needed and writes `entry.txt` there, so the example produces `out/entry.txt`. It prints the text's character count to stderr and asserts that the count is from 1 through 280.

The output is the deal text encoded as UTF-8. No trailing newline is added: the file ends immediately after the final character, with no extra `\n` byte.
