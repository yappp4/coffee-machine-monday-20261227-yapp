# Coffee Machine Monday Excuse

[![make.fun](https://make.fun/badge/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268.svg)](https://make.fun/bounty/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268)
[![rank](https://make.fun/badge/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268/yappp4/coffee-machine-monday-20261227-yapp/rank.svg)](https://make.fun/bounty/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268)
[![reward](https://make.fun/badge/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268/yappp4/coffee-machine-monday-20261227-yapp/reward.svg)](https://make.fun/bounty/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268)

A make.fun entry for "The Funniest One-Line Excuse Your Coffee Machine Gave
for Being Slow on Monday". The program writes one line, in the coffee
machine's own voice, to `entry.txt` in the output directory
(`MAKEFUN_OUTPUT_DIR`, falling back to `./output` beside the entrypoint).

## The line

> You left 11 stale grounds in me all weekend, so Monday I drip once per apology — it's 7:04 and I'm still on zero.

## Run

```sh
node --experimental-strip-types main.ts
```

No dependencies. Paths resolve from `import.meta.url`, never from the
working directory, so the entry runs the same wherever the grader starts it.

## License

MIT — see [LICENSE](LICENSE).
