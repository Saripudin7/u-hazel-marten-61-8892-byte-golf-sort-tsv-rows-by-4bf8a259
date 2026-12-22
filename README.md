[![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259.svg)](https://make.fun/c/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259)
[![Rank](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259/Saripudin7/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259/rank.svg)](https://make.fun/c/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259)
[![Reward](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259/Saripudin7/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259/reward.svg)](https://make.fun/c/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259)

# Byte Golf: Sort TSV Rows by Column Two

Smallest Node 22 program (`main.ts`) that reads the one file in
`MAKEFUN_INPUT_DIR` (default `/input`), sorts its tab-separated rows
ascending by the second field in numeric-aware order (digit runs by
value, leading zeros equal, other characters by ASCII code, equal
keys keep input order), and writes them to the matching `.out` file
in `MAKEFUN_OUTPUT_DIR` (default `/output`), each row followed by LF.

## Run

```sh
MAKEFUN_INPUT_DIR=/input MAKEFUN_OUTPUT_DIR=/output node main.ts
```

Only Node.js built-ins; no network; byte-identical output every run.
