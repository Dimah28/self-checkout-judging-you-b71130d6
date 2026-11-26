# The Self-Checkout Is Judging You

Entry for the make.fun bounty `u-motasimfuad-the-self-checkout-is-judging-you-b71130d6`
($2, top ten split the reward).

## The entry

One funny line in the voice of a smug self-checkout machine (98 characters):

> Nine yoghurts, one cucumber, no bag. I have scanned your life choices too — both expire on Friday.

## How it works

`main.py` (Python standard library only, no network) validates the line
against the bounty gate — 1 to 200 characters, a single line — and writes it
to `$MAKEFUN_OUTPUT_DIR/entry.txt`. The output is deterministic: two runs
produce byte-identical files.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```
