[![make.fun · u-anhtan7d123-funniest-one-line-review-of-your-own-6b31f1fd](https://make.fun/badge/u-anhtan7d123-funniest-one-line-review-of-your-own-6b31f1fd.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-review-of-your-own-6b31f1fd)
[![rank](https://make.fun/badge/u-anhtan7d123-funniest-one-line-review-of-your-own-6b31f1fd/AARenor/mf_u_anhtan7d123_funniest_one_lin_2_0849/rank.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-review-of-your-own-6b31f1fd/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-funniest-one-line-review-of-your-own-6b31f1fd/AARenor/mf_u_anhtan7d123_funniest_one_lin_2_0849/reward.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-review-of-your-own-6b31f1fd)

## Run

Use Python 3.13 with the standard library only:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the destination folder and writes `entry.txt`, so this command produces `out/entry.txt`. When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is used; when both are unset, the destination is `/output`.

The file contains UTF-8 bytes with no trailing newline. The character count is printed to standard error.
