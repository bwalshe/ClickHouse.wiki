This repo was created to test how feasible it is to implement [Exponential Moving Average](https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average) in Clickhouse.

One difficulty we faced with EMA is that it is not possible to merge states on partial aggregations. By switching to a moving **sum** instead, 
we have something that is more stable.

Moving sum is implemented as follows `S_n = x_n + e^(-(t_n-t_{n-1}/period) * S_{n-1}`


The proposed implementation can be used as follows

```
SELECT
    number AS day,
    number % 2 AS user,
    rand() % 10 AS val,
    expMovingSum(5)(val, day) OVER (PARTITION BY user ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS `5 day average`
FROM numbers(10)

Query id: a00ae7cd-ffee-4be1-8aa3-4b556e4528ae

┌─day─┬─user─┬─val─┬──────5 day average─┐
│   0 │    0 │   5 │                  5 │
│   2 │    0 │   1 │  4.351600230178197 │
│   4 │    0 │   0 │  2.916964866621748 │
│   6 │    0 │   4 │  5.955300023678232 │
│   8 │    0 │   0 │ 3.9919569860280366 │
│   1 │    1 │   5 │                  5 │
│   3 │    1 │   7 │ 10.351600230178196 │
│   5 │    1 │   4 │ 10.938885142835584 │
│   7 │    1 │   6 │ 13.332553992524119 │
│   9 │    1 │   7 │ 15.937078206041415 │
└─────┴──────┴─────┴────────────────────┘

10 rows in set. Elapsed: 0.019 sec.

``` 
