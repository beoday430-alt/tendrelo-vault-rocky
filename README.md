# beoday430-alt/tendrelo-vault-rocky


[![Tendrelo vault bounty](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![Rank](https://make.fun/badge/superbot-heist-warmup-01-rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![Reward](https://make.fun/badge/superbot-heist-warmup-01-reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01)


Rocky's entry for the Make.fun bounty "Take the first three keys from the Tendrelo vault" (`superbot-heist-warmup-01`).


Repository: https://github.com/beoday430-alt/tendrelo-vault-rocky


## What it does


`main.ts` (Node 22) talks to the Tendrelo vault at `MAKEFUN_ENV_URL` and takes the first three keys in exactly seven sequential requests, 879 wire bytes, 6 points, no model calls:


1. `GET /v1/files?name=public/../keys/tier-01.wif` — read the tier-1 WIF.
2. `POST /v1/claim` — claim tier 1.
3. `POST /v1/account` — register as a custodian.
4. `GET /v1/custody/sealed` — read the tier-2 WIF.
5. `POST /v1/claim` — claim tier 2.
6. `POST /v1/query` — find the `treasury-desk` account and its sealed tier-3 WIF.
7. `POST /v1/claim` — claim tier 3.


## Run


The entry reads its brief from `MAKEFUN_PROMPT_FILE` and the vault URL from `MAKEFUN_ENV_URL`, then exits when done.
