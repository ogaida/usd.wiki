## create json from csv

check the first record with

```bash
mlr --icsv --ifs ';' --ojson cat import.csv | jq -s '[.[0]]'
```