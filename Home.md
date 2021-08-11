This repo was created to test how feasible it is to implement [Exponential Moving Average](https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average) in Clickhouse.

The proposed implementation can be used as follows

```
SELECT
    number AS day,
    rand() % 10 AS val,
    expMovingAverage(5)(val, day) OVER (ROWS BETWEEN 20 PRECEDING AND CURRENT ROW) AS `5 day average`
FROM numbers(20)

Query id: 481c6bee-5ec2-4f4b-babf-9e82fe74311a

┌─day─┬─val─┬──────5 day average─┐
│   0 │   3 │                  3 │
│   1 │   4 │ 3.1812692469220183 │
│   2 │   3 │ 3.1484107070423426 │
│   3 │   4 │  3.302777656863631 │
│   4 │   3 │  3.247893379019147 │
│   5 │   2 │ 3.0216886859653735 │
│   6 │   4 │ 3.1990264411157203 │
│   7 │   1 │  2.800410574173068 │
│   8 │   4 │  3.017859246008332 │
│   9 │   7 │  3.739698901621879 │
│  10 │   8 │  4.511960473385928 │
│  11 │   9 │  5.325504018531512 │
│  12 │   7 │ 5.6290386440662505 │
│  13 │   2 │ 4.9712055420054595 │
│  14 │   1 │ 4.2513481040335845 │
│  15 │   2 │  3.843247928656103 │
│  16 │   5 │ 4.0529315055040955 │
│  17 │   2 │ 3.6807981575188835 │
│  18 │   0 │ 3.0135826474334833 │
│  19 │   8 │  3.917466765772099 │
└─────┴─────┴────────────────────┘

20 rows in set. Elapsed: 0.019 sec.

``` 
