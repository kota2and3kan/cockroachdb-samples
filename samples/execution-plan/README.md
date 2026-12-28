# See execution plan by using `EXPLAIN` and `EXPLAIN ANALYZE` with TPC-C tables

> **Note:** This sample requires a CockroachDB deployment in a local k8s. See the [README](../../README.md) in the repository root for setup instructions.

## Initialize TPC-C tables

```console
kubectl exec -it cockroachdb-client -n crdb -- ./cockroach workload init tpcc --warehouses 10 --drop 'postgresql://root@cockroachdb-public:26257?sslcert=cockroach-certs%2Fclient.root.crt&sslkey=cockroach-certs%2Fclient.root.key&sslmode=verify-full&sslrootcert=cockroach-certs%2Fca.crt'
```

## Run SQL CLI

```console
kubectl exec -it cockroachdb-client -n crdb -- ./cockroach sql --certs-dir=./cockroach-certs --host=cockroachdb-public --database=tpcc
```

## Run queries

### Index

- [Point Query by Primary Key](#point-query-by-primary-key)
- [Full Scan](#full-scan)
- [Query by Secondary Index](#query-by-secondary-index)
- [Point Query by Composite Primary Key](#point-query-by-composite-primary-key)
- [Range Query with BETWEEN](#range-query-with-between)
- [Query with IN](#query-with-in)
- [Lookup Join](#lookup-join)
- [Hash Join](#hash-join)
- [Merge Join](#merge-join)
- [Cross Join](#cross-join)
- [ORDER BY](#order-by)
- [ORDER BY and LIMIT (top-k)](#order-by-and-limit-top-k)
- [LIMIT and OFFSET](#limit-and-offset)
- [HAVING](#having)
- [DISTINCT](#distinct)
- [Correlated Subquery](#correlated-subquery)
- [CTE (Common Table Expression)](#cte-common-table-expression)
- [Recursive CTE](#recursive-cte)

### Point Query by Primary Key

#### EXPLAIN

```sql
EXPLAIN SELECT * FROM warehouse WHERE w_id = 0;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN SELECT * FROM warehouse WHERE w_id = 0;
                                                               info
----------------------------------------------------------------------------------------------------------------------------------
  distribution: local

  • scan
    estimated row count: 1 (10% of the table; stats collected 45 seconds ago; using stats forecast for 51 minutes in the future)
    table: warehouse@warehouse_pkey
    spans: [/0 - /0]
(6 rows)

Time: 2ms total (execution 2ms / network 1ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE SELECT * FROM warehouse WHERE w_id = 0;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE SELECT * FROM warehouse WHERE w_id = 0;
                                                              info
---------------------------------------------------------------------------------------------------------------------------------
  planning time: 468µs
  execution time: 511µs
  distribution: local
  plan type: generic, re-optimized
  rows decoded from KV: 1 (54 B, 1 gRPC calls)
  regions: local

  • scan
    sql nodes: n3
    kv nodes: n3
    regions: local
    KV time: 366µs
    KV rows decoded: 1
    sql cpu time: 38µs
    actual row count: 1
    estimated row count: 1 (10% of the table; stats collected 7 seconds ago; using stats forecast for 54 minutes in the future)
    table: warehouse@warehouse_pkey
    spans: [/0 - /0]
(18 rows)

Time: 2ms total (execution 1ms / network 0ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL) SELECT * FROM warehouse WHERE w_id = 0;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyMUO-L1DAQ_e5fEeaTSsq2dfG8gKDcVizs_XC7oCBlmUtm98K1TU1S9urS_12S6nkKgp9m8mby5r13AvetAQHFl5v1-_KKPV-V1bb6tH7BqmJdXGzZS_Zhc33JjmjpzgyO2OePxaZgx51W7C1LgUNnFF1hSw7EV3gFNYfeGknOGRugU1wo1QOIlIPu-sEHuOYgjSUQJ_DaNwQCtnjb0IZQkV0EYkUedRNpH8-_e-x2_T2NwOHCNEPbORElcXbcddhSqM5bIr_LnvR56KX244yhj4vfdR-Kx4dQRq-AQ9Vj4FykixTqiYMZ_G_hzuOBQGRPnJYrEOnE_9_shlxvOkd_-PzXpfSvS0k21RxIHWhO2JnBSrqxRsbd-XkdiSKgyPl5ms2Psvs1CslgO8uvOewbE3IEAaRknmf7s2QppUqWy3NM8Cx_neT0Zq-W6a3MzxHCBzy4YKy6M8dIux37IGuPjSMOl3hPK_JkW91p57X8OZmmZz8CAAD__wdp0Q8=
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL) SELECT * FROM warehouse WHERE w_id = 0;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyMUtFuEzEQfOcrVvsE6KJcmoS2lpAQaRBVKa3SqjygKNram9Sq73y195SEKp_FD_BlyOe2FBAST96dnZud1c09xjuHCi-mn6aTS3gNH2Znp7CmwDe-jQxfPk5nU1gvrIG3UGKBtTf8mSqOqL7iEOcFNsFrjtGHBN13hGOzQVUWaOumlQTPC9Q-MKp7FCuOUeElXTueMRkO_SRsWMi6TvZp_bunatHc8hYLnHjXVnVUnaUC1ouaKk5vlMAsi8Gzei_V2so2YyQd8Ztt0iO0Sc9WDBZ40VDS7Jedk5MrSEdEBfUwt4FX1ieG85pcxsRWrGB0UP74Hh9Yfh3BsPaGjYJBBq-3whECk1EwHsH7jK5m5xPQ5Fx8IjZkwyMxQadXkwlE4Qa0b2uBl7yRvq3llYJsMxOYb_8mDPpJoaINVFz5sAVyybkkX3slnNhkI9450E37eMg433FNom84gm-laSVb6Q77Bcx3Bebu4ddGoRWjGjzLwvERqnJX_H8cZhwbX0f-LQn_2lT-sak32M0LZLPinMHo26D5PHjdcXN71gl1gOEoeTrIzXH9OErZoSrbnxe4dD4lDRUeHoxHtCy5p9_QXm-0HI96pIl7-_tDfTAiczhc7mP6gFYxHXZx49ed7OW2SbaW5CIXeEq3fMTCobK1jWL1w2S3e_EzAAD__6Z3JeA=
```
</details>

---

### Full Scan

#### EXPLAIN

```sql
EXPLAIN SELECT * FROM order_line;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN SELECT * FROM order_line;
                                          info
----------------------------------------------------------------------------------------
  distribution: full

  • scan
    estimated row count: 2,998,165 (100% of the table; stats collected 11 minutes ago)
    table: order_line@order_line_pkey
    spans: FULL SCAN
(6 rows)

Time: 2ms total (execution 1ms / network 0ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE SELECT * FROM order_line;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE SELECT * FROM order_line;
                                          info
----------------------------------------------------------------------------------------
  planning time: 312µs
  execution time: 1.2s
  distribution: full
  plan type: custom
  rows decoded from KV: 3,028,132 (227 MiB, 24 gRPC calls)
  DistSQL network usage: 197 MiB (1,825 messages)
  regions: local

  • scan
    sql nodes: n1, n2, n3
    kv nodes: n1, n2, n3
    regions: local
    KV time: 2s
    KV rows decoded: 3,028,132
    sql cpu time: 1.2s
    actual row count: 3,028,132
    estimated row count: 2,998,165 (100% of the table; stats collected 11 minutes ago)
    table: order_line@order_line_pkey
    spans: FULL SCAN
(19 rows)

Time: 1.191s total (execution 1.191s / network 0.001s)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL) SELECT * FROM order_line;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzUk01v2zAMhu_7FQZP2yDDlpwmjU8b2g4I0K81OQwYAkOxmFaoLLmSvC4I8t8Hy0vzgW5Ic-uNFIn3JR9JS3BPCnK4-HF7-XV0HX08H40n4--Xn6LxxeXF2ST6HH27u7mKjBVoCyU1AgFtBF7zCh3kP4ECAQYEMpgSqK0p0Tlj29IyNI7Eb8hTAlLXjW-PpwRKYxHyJXjpFUIOEz5TeIdcoE1SICDQc6mC_Mb4yyYs6kdcAIEzo5pKuzwyqjCFFKQNxDp4Xge6qWZoQyjXZ66pa7XY9AhU8hfaRdGlTw3XXvoFAQJtzivTaN91SucLqecGCIxr3trHSUwTlsSDwUmSRVyLiGaR8Q9oHUxXBEzjN8s7z-8RcrpFa3QOeboiW8Do4cDoOwS2zSvA6ycxy3ppMgj0Tt8Kj-7AY4fDY-8U3guvQG-YxIymJwllRz4-9k9-G2yNDkhQ7CCbrl4hfG1iUyfZXuPro7C9UbK3XOUdutpohwc5pXtOMW1nR3GP3aLONLbEW2vK0NulN0EoHAh0vqtmXTLSoURbB4u8evnG20r0WCW6r8SOVWL7Stl_lXo7SunudlMCc2Xahww58H7GZqfDWXw6YIO4N6c85jPBY9bvlcO-GFI-bD_YXPF7117b-ME8B9nJom6hz7lySOCKP-I5erSV1NJ5Wf6trFYf_gQAAP__1sQyRQ==
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL) SELECT * FROM order_line;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzUls1u4zYXhvffVRBcfS2oSqT-tSqamQJBm5lBEsymCAxaOnaIUKJCUpO4QS6rN9ArK0RJ8U9sJy66mZ14eHgO39cPST9hcy9xga8-_v7x7Br9iH69_HyBlK5Az6RoABPcqAo-8RoMLv7AFBPMMMEhviG41aoEY5Tup55c4nn1iIuAYNG0ne3DNwSXSgMunrAVVgIu8DWfS7gEXoH2A0xwBZYL6cqvG_-8_py1d7DCBJ8p2dWNKZCSMzUTFek_qunjYfpounoO2n2KKWa6tpWrdU4FUnwDvZoNw_uON1bYFcEE92Neq66xQ6YwdiaahcIEX7W8b-_5HvWZ76Vp7IeINxWiIVL2FrTBBP_2FfVGmAI1dBhqWArVL5Sq5HKIWVFDgfI4rcc1Wj0YVEGpKqgKRAmNU5InyTA5X1kwSAOvCpQl6EL8MsSXl1_OUMmlNAXKh1DLhZ5SN6tcfD07Q8ZCi8peG_o_PFpfNPaHl7Q09ymhSU6iNHhZAHD3ekEc-nEPQc0fUQ210ivEZS_Our0H4wbNvURl241a4zx2WufclrdgkOps21nXPeyNcgZsBMed3zwTPERHmozlS8AF3cDv_AMugmeyQSB9P4H0OyRwE0BHY-J7LIwCP3U4ZntpZG_RGFO2n8aEZj0Yr1mM0v0sxq9ZXNc4QuKY5CcsJFnGjlNIY5_Gp1IYBvspTIJol8Fpx-8lkG4RyN5PIPtOCXyBziGY-x6jQexTduxKDN-CkB64D1nMSBxlrxnMo_0M0mDfhbguc_RCHNN8SliSkCiMjqPIUp-lp6KYMHbgQmTsFYzrnb8XR3YQxzWFXeMIg2qLwJvnPcB-Up5q_XAbVXiEsrNCNaOkQdC2zP0iGcnjfFdkSAKWkSQLD4pkOyLDU87cJZhWNQZ2xO7vFOx08mjvClRLGCw0qtMlfNGqdLnD8LMr5AIVGDvMhsPgvHFT1HVwzXAD9kHpOyS5haZcFShj6d9_9XZNMw9c2Olg_BQat3MDWnAp_uSbxudRvbnO2aqhBPFt9-_ElDKdoZcclo2YThk1GMOXsFMoy__FI96L1sDrl5d60z7639lHD9qXJLQ-7B-Njvq3frwOuZfkb5uXhMmJL8-mbXTXNnaqbVMltlspPFop2qoUbP-UNwQvpOrfFFzgxaJK5-WCe8livvCilOZelqeZl7CUsyCdzxdJf0suJF-a_mBe3aoHV_Z61fbHasGlAYIv-B18AAu6Fo0wVpTjzPPz__4JAAD__7K1C5Q=
```
</details>

---

### Query by Secondary Index

#### EXPLAIN

```sql
EXPLAIN SELECT * FROM customer WHERE c_w_id = 0 AND c_d_id = 1 AND c_last = 'BARBARBAR';
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN SELECT * FROM customer WHERE c_w_id = 0 AND c_d_id = 1 AND c_last = 'BARBARBAR';
                                                                                                                                        info
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  distribution: local

  • index join
  │ estimated row count: 2
  │ table: customer@customer_pkey
  │
  └── • scan
        estimated row count: 2 (<0.01% of the table; stats collected 18 minutes ago)
        table: customer@customer_idx
        spans: [/0/1/'BARBARBAR' - /0/1/'BARBARBAR']

  index recommendations: 1
  1. type: index creation
     SQL command: CREATE INDEX ON tpcc.public.customer (c_w_id, c_d_id, c_last) STORING (c_first, c_middle, c_street_1, c_street_2, c_city, c_state, c_zip, c_phone, c_since, c_credit, c_credit_lim, c_discount, c_balance, c_ytd_payment, c_payment_cnt, c_delivery_cnt, c_data);
(14 rows)

Time: 2ms total (execution 2ms / network 1ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE SELECT * FROM customer WHERE c_w_id = 0 AND c_d_id = 1 AND c_last = 'BARBARBAR';
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE SELECT * FROM customer WHERE c_w_id = 0 AND c_d_id = 1 AND c_last = 'BARBARBAR';
                                         info
--------------------------------------------------------------------------------------
  planning time: 561µs
  execution time: 3ms
  distribution: local
  plan type: custom
  rows decoded from KV: 2 (624 B, 2 gRPC calls)
  regions: local

  • index join (streamer)
  │ sql nodes: n3
  │ kv nodes: n2
  │ regions: local
  │ KV time: 1ms
  │ KV rows decoded: 1
  │ sql cpu time: 127µs
  │ actual row count: 1
  │ estimated row count: 2
  │ table: customer@customer_pkey
  │
  └── • scan
        sql nodes: n3
        kv nodes: n1
        regions: local
        KV time: 1ms
        KV rows decoded: 1
        sql cpu time: 43µs
        actual row count: 1
        estimated row count: 2 (<0.01% of the table; stats collected 18 minutes ago)
        table: customer@customer_idx
        spans: [/0/1/'BARBARBAR' - /0/1/'BARBARBAR']
(29 rows)

Time: 4ms total (execution 4ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL) SELECT * FROM customer WHERE c_w_id = 0 AND c_d_id = 1 AND c_last = 'BARBARBAR';
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyUUn9r2zAQ_X-fQtw_TYZC4mRljaGQrvFYRn8tCWywBqNK51ZUljxJXuuVfPch20mzjnYrGPTu3fF873EP4H4oiCH5dnFyNDsjnelssVx8OemSRXKSHC_JW_Jxfn5KeOm8ydGSr5-SeUI6HZ7epVKQQzLokqOzKenwVDRE1N0yijlPDsneh6N58-11gYI2As9Yjg7i7zCCFYXCGo7OGRuoh3pgJu4hHlCQuih9oFcUuLEI8QN46RVCDEt2pXCOTKDtD4CCQM-kqmU3-042IJXiHigcG1Xm2sWEp1JQ0iwd3rv2zaR1PoCwO1BYFCyM9wf9qH8JWyOX0Pub6l9YzOR9ogVQOC99TCYjOhnSSQSrNQVT-kcvzrNrhDjaMT-bQjxY0__3_9lI3dqP_mW_uMXqVf5zKYTCTRLhdd4i-jTawcOAufRVwzGPFCgQnv6SRaCKG6NrDSc1rwG3KKR_RKmSeb2HdNyUuu5cMcXa8cqLtGBVjtq3ym2V8mZWoJI_0Vbbmnn2bNrDJ2lHr0l7jq4w2uEfST_3p8GTP_Wi9YoCimtsTtyZ0nK8sIbXs015XgvVhEDnm27UFDO9aYXoWb49ll2l6EWl4UtKKwqZMuEKIIYxx_fZaLTfY_xA9N7x_XGPMcF6B_s4YuNojBmGE88Uu3YhosWNuatll1URDGZMOaRwym5xih5tLrV0XvK2s16_-R0AAP__icV2QQ==
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL) SELECT * FROM customer WHERE c_w_id = 0 AND c_d_id = 1 AND c_last = 'BARBARBAR';
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyslOFu2zYQx7_vKQ73pclAw6ITJxuBAmkdD8u6NIETdB9WQ6DJs0OEElWSWqwFfqy9wJ5soCQ7aYu0KxrAAO_-PP91R_2oewwfLAq8mv4-nVzDj_DL7OIcVB2iK8jDH79OZ1PY21P5XW40vIRsH169PYU9letO4Ps7xcoQ4SW8eP1q1v1e7CPD0ml6KwsKKP7EA5wzrLxTFILzSbpvC870GkXG0JRVHZM8Z6icJxT3GE20hAKv5cLSjKQmP8yQoaYojW1tt_2ebIPc6DUynDhbF2UQoHKjGXRNp_WuX5fGh5iC1DsyvKpkKh9mQz58j7tB3uPgc2l46Wlp1tNSI8OLOgo4OWAnI3bCkeGbd5DmCgLKPvW0Mi6ZW6ek7bRoChLAi9CXuLsAmpTTpAX0_1s0kQJ4klrA-Gd43amr2eUElLQ27Aorafy2MEnn7yYTCJEqUK4uI-zROg5NGfcF8OFDAdHtUwWFXENBhfMNSJvajqmvUQZvTGojfLCgqrqfYnz47z9pjoWM6oYCuDpW6VCSUTvYgzDfMOyy_lWHKFeEgj9i4-wURbZh_x-P35wpezr41-iobqn5JjwKo7WlLShpDdETxZw_ikcpViY2nSYjMWQIKv_bVEmqblzZegRTqjZQnrSJD1FuTdH2YUL7SlK8kFb25U3UeSWbgsrYO_dZrrpaTdb8Rb7Z5TLKj2EcPSOMR-PnoTFrr_NXaawDaUhHLQvyT9J5sKUzbSdCIxUVaBNuoQ5yRQIy-BxefsS_m97RJ_Tyb6F3RqFyZaCPyH3qSdknTxrwzZwh6RV1X9Tgaq_o0jvV1nbpRWvUCppC7HZ5l5yV263ufHeX77ET_6LT6EtOc4ZL69KtQoF0OBovuD4e0NHhT4PDjA4GMiM94Pw4o2M9lotl4mFp5SqkI7q6cXet7XVTpQGX0gZieC5v6ZQi-cKUJkSj-p3N5of_AgAA__9nozEF
```
</details>

---

### Point Query by Composite Primary Key

#### EXPLAIN

```sql
EXPLAIN SELECT * FROM stock WHERE s_w_id = 0 AND s_i_id = 100;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN SELECT * FROM stock WHERE s_w_id = 0 AND s_i_id = 100;
                                     info
-------------------------------------------------------------------------------
  distribution: local

  • scan
    estimated row count: 1 (<0.01% of the table; stats collected 4 hours ago)
    table: stock@stock_pkey
    spans: [/0/100 - /0/100]
(6 rows)

Time: 2ms total (execution 1ms / network 0ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE SELECT * FROM stock WHERE s_w_id = 0 AND s_i_id = 100;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE SELECT * FROM stock WHERE s_w_id = 0 AND s_i_id = 100;
                                     info
-------------------------------------------------------------------------------
  planning time: 670µs
  execution time: 1ms
  distribution: local
  plan type: custom
  rows decoded from KV: 1 (315 B, 1 gRPC calls)
  regions: local

  • scan
    sql nodes: n3
    kv nodes: n1
    regions: local
    KV time: 1ms
    KV rows decoded: 1
    sql cpu time: 76µs
    actual row count: 1
    estimated row count: 1 (<0.01% of the table; stats collected 4 hours ago)
    table: stock@stock_pkey
    spans: [/0/100 - /0/100]
(18 rows)

Time: 3ms total (execution 3ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL) SELECT * FROM stock WHERE s_w_id = 0 AND s_i_id = 100;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyMkdFr2zAQxt_3V4h7aoZC5CZNFsNgpfGYIU27OLDBMEaxLpmIbbnSmS4E_-9D9lpvg8Fe7N_3nXz6fHcB91RACNHXx_VtvGFXqzjZJZ_XI5ZE6-hux96yj9uHe-bI5Cf25VO0jdiVy54zrdh7JkbsdrPyhu6NQIgRcKiMwo0s0UH4DaaQcqitydE5Y7116Q7E6geEgoOu6oa8nXLIjUUIL0CaCoQQdnJf4BalQjsRwEEhSV10bbtEH7pnVp_wDBzuTNGUlQtZn4ezPqh_PzWyIk1nz0o7ykQw4PWA0wFnA95w4PCq5kNhMeC7AZevGAiPZ-oyGKvQZnlFXlgsDeGLUpIkcEhq6eNPxCQQYiIgbTmYhob5OJJHhDD4baDxCkLR8v-f6RZdbSqHf4zzXzeJv24aB23KAdUR-0U609gcH63Ju7O9fOgadYZCR3016EVcvZQcWZRlHz_lcCiMXxaEsJwFi3yOh_FcSRzPrm_UWOJCjfdztZT7vVB5MAX_gTw6_2PJd_Pctd2dax_rIAuHHO7lCVdIaEtdaUc6_1Vp2zc_AwAA__8GffYS
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL) SELECT * FROM stock WHERE s_w_id = 0 AND s_i_id = 100;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyMUt1qGz0Qvf-eYpir5EPGUhw7ieCDr3VcGtL84IT0ohijlSaO8O5qI2lJTPBj9QX6ZEUrJ9sfCr3ZPefM0eiMmBcMjyVKvJl9mk1v4V_4ML-6gBCdXsPnj7P5DPbC8mlpDfwHfB_eXZ4mwWZBcL6PDGtn6FJVFFB-wREuGDbeaQrB-SS9dIYz84ySM7R108YkLxhq5wnlC0YbS0KJt6ooaU7KkB9yZGgoKlt2bbtE_3ffZbOmDTKcurKt6iAh52GQg6b_Y6vqaOMmYWNDXHLRw4Mejnp42MMxQ4ZvbNIXjnp43MOTNyh4gpvYZXDekF_qOibiqXKRXplRUSHDm0al-EM-FJx3A5_fQXqrIKEWmXpaWZdcpdOqzFq0FUkQVdhZ3FMAQ9oZMhJ254pNpACelJEwEmN4n-XV_HoKWpVleHM2yvpXZ5Iu7qZTCJEa0K6tI-zRcxzaOu5LyCGzgWj9u0EMU4dKPUNFlfMbUGXKHVOwAw7nNsUIjyXopt2NcSy-fU2DFCrqBwrg2ti0MUfpJuuFxZZhZrv9CVGtCKX4YeHOTlHyLfv7nZtTaFwd6Kd1-9NN_JebBmK7YEhmRXnRg2u9pmvvdOfN9Kpr1AmGQsxVkclZ_VoK0ZOqcvwFw_vSpWVGiaOCivGkGA1ODrgeHPLJeKAKPh5MTvSRmBwJcWzGmA6oVUiD3Ty4p67t7aZJse5VGYjhhVrTKUXyla1tiFbvKtvtP98DAAD__3v2SDg=
```
</details>

---

### Range Query with BETWEEN

#### EXPLAIN

```sql
EXPLAIN SELECT * FROM stock WHERE s_w_id BETWEEN 2 AND 5;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN SELECT * FROM stock WHERE s_w_id BETWEEN 2 AND 5;
                                       info
----------------------------------------------------------------------------------
  distribution: full

  • scan
    estimated row count: 399,800 (40% of the table; stats collected 4 hours ago)
    table: stock@stock_pkey
    spans: [/2 - /5]
(6 rows)

Time: 2ms total (execution 1ms / network 0ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE SELECT * FROM stock WHERE s_w_id BETWEEN 2 AND 5;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE SELECT * FROM stock WHERE s_w_id BETWEEN 2 AND 5;
                                       info
----------------------------------------------------------------------------------
  planning time: 601µs
  execution time: 322ms
  distribution: full
  plan type: custom
  rows decoded from KV: 400,000 (130 MiB, 14 gRPC calls)
  DistSQL network usage: 106 MiB (242 messages)
  regions: local

  • scan
    sql nodes: n1, n2, n3
    kv nodes: n1, n2, n3
    regions: local
    KV time: 557ms
    KV rows decoded: 400,000
    sql cpu time: 250ms
    actual row count: 400,000
    estimated row count: 399,800 (40% of the table; stats collected 4 hours ago)
    table: stock@stock_pkey
    spans: [/2 - /5]
(19 rows)

Time: 324ms total (execution 324ms / network 0ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL) SELECT * FROM stock WHERE s_w_id BETWEEN 2 AND 5;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzklV9P2zwUxu_fT2Gdq3eTo9pOS9NcjdFMqwSFtZWYNFWRGx8gIo2D7YpVqN99sguEVmyi3HLTPsfHevzkd_LnAexdBSlkPy9Oj0dj8v9wNJ1Nf5x-ItPsNDuZkc_k2-T8jFini1ty-T2bZMTm93mpyNdsdpllYyLI8XhIekCh1grHcokW0l_AgYIACjHMKTRGF2itNr71EDaO1G9IGYWyblbOL88pFNogpA_gSlchpDCTiwonKBWajvdT6GRZBfsQ6Ev4zZtbXAOFE12tlrVNic3LvFT0Maj_v1vJ2pVu7bUqrcsZb6VoZdzKbit7FCg8V0dto9_KpJWDZ8mZl2sXMmij0ORF7XxhcKkdPlVKOgkUpo308Tuiw3tcsKgjOvGg102IrBU5ItrdoLEw31DQK9dSs05eI6T8BebREFK-oS9I87eTFh-JdADsSffio_6WdHwoabFDWrydNPtApKOn2zowTg5lzP7KuEW7qkMeVDtY55tXpjDWkW468d7G16OIvSjxIeOeoG10bfFNJ7G9kyLus6O6xu2FWr0yBV4YXYS92_I8GIUFhdZtu_G2GNWhxf0JBuXy-b3w0om_10nsO4n3OrF9p_ifTt0dJ7brNKdwVWn_lEAKqNSiu5CDiCfYi7p9NogWuFBRwZB1-0nSTxL_5bqq5LX1Y5ve6PtgO1s3HvqVrCxSOJO3OESHZlnWpXVl8djZbP77EwAA__-kRl9p
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL) SELECT * FROM stock WHERE s_w_id BETWEEN 2 AND 5;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzkls1u4zYQx-99CoKntqAhUtT3qd3ERYNtsoskyB6KwGCkiUNEEhWSbuIGeay-QJ-sECXZsa04MdDbXuzhcDSc-etHUs_YPJQ4wxfTP6ZHl-hn9Nv5l1NkrMrv0bffp-dTZGaPM1mgT9PLb9PpGfLRr2fHKMQE16qAM1GBwdmfmGGCfUwwx9cEN1rlYIzS7dSzCzwpnnBGCZZ1s7Ct-5rgXGnA2TO20paAM3wpbko4B1GA9tp8BVghS5feFfSL-50197DEBB-pclHVJkNmJmeyIH2h7f_DQtRW2mVrF9LYGWVr01-bfG0GazMkmODVKFpPxGszWZvpymS0NZfW1aB0AXqW17YdaKiUhWFUCCswwReNaMv3fI-FzKcTz_d4GgYJEnWBIqTsHWiDCf58hVoFTYZq1g01zKVqny1VLsrOZ2UFGWJxWvXPaPVoUAG5KqDIEAsoSbjfTd0sLRikQRQZCiJ0Kj91_vn51yOUi7I0mXvDn69QI6QeQtc5Tq-OjpCx0KBcLWqLfoQn68na_rQK8lgQkihkq2CA-5HgyGMRJrgST6iCSuklEmXblHU1074081CivFn0PabUtXgjbH4HBqmFbRY2Q4wnmGDX9crVF3z9QnDn68kzVswBZ-wVqifHOGMv5BWt7OO0-t8TrQ7SltaQR3FHazBKq_8urX4wTmvKCI3jXVg5HYeV78K6SrGH1S7GSwPCHTx7SE299FBOw2SU0yTdxrQv9aOU-huU-h-nlH5HlE6GY9XxmYzyyd_j0w_iN07TKCE0ZbuAhuE4oNHIabrKse807YI8FnOScv7OaZp67GBKGY3Gj9Mo3DlO-4o_Cip9E9Q1n4vavVQoNti8fhlB-UxNVOPxTYjhCfKFlaru2-E0-Pcfs9Oln_LOvd0mT_3tNgNKCaX0zTb9rTb5IfvxHEyjagNb7Y6vRLdWmrBWFyjm0Ilo1ELn8FWr3MV2wy8ukXMUYGw3y7vBSe2mmFvBLYZrsI9K36NSWKjzZYaYw2FwPwppB2mD7tuiAANailL-LV4Jz8KN55yiGnKQf21-fgwBw64ZIqKgx3MIqMAYMYfNLNGBF3_bqAZRrW7315Kx_0uyNIg6ukZU83m4TzW6T7XVHfaWaIH_vmhpeNAl9Foxf1sx_1DFhkx0OxPfmynYyEQ3M10TfFuq9l7CGY4DGkKcJpNEFNEkKNJkIhgEE85iDgHkYQxtq7elmJt2H17cqUeX9nLZtLvoVpQGCD4V93AMFnQla2mszPuZl5cf_gsAAP__wAMvww==
```
</details>

---

### Query with IN

#### EXPLAIN

```sql
EXPLAIN SELECT * FROM stock WHERE s_w_id IN (0, 3, 6, 9) AND s_i_id = 100;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN SELECT * FROM stock WHERE s_w_id IN (0, 3, 6, 9) AND s_i_id = 100;
                                        info
------------------------------------------------------------------------------------
  distribution: local

  • scan
    estimated row count: 4 (<0.01% of the table; stats collected 4 hours ago)
    table: stock@stock_pkey
    spans: [/0/100 - /0/100] [/3/100 - /3/100] [/6/100 - /6/100] [/9/100 - /9/100]
(6 rows)

Time: 2ms total (execution 2ms / network 1ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE SELECT * FROM stock WHERE s_w_id IN (0, 3, 6, 9) AND s_i_id = 100;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE SELECT * FROM stock WHERE s_w_id IN (0, 3, 6, 9) AND s_i_id = 100;
                                        info
------------------------------------------------------------------------------------
  planning time: 538µs
  execution time: 2ms
  distribution: local
  plan type: custom
  rows decoded from KV: 4 (1.3 KiB, 2 gRPC calls)
  regions: local

  • scan
    sql nodes: n3
    kv nodes: n1, n3
    regions: local
    KV time: 2ms
    KV rows decoded: 4
    execution time: 3µs
    sql cpu time: 103µs
    actual row count: 4
    estimated row count: 4 (<0.01% of the table; stats collected 4 hours ago)
    table: stock@stock_pkey
    spans: [/0/100 - /0/100] [/3/100 - /3/100] [/6/100 - /6/100] [/9/100 - /9/100]
(19 rows)

Time: 4ms total (execution 3ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL) SELECT * FROM stock WHERE s_w_id IN (0, 3, 6, 9) AND s_i_id = 100;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzkklFr2z4Uxd__n0Lcp-aPTCQ7zWLDYKXJWCBNuySwwQhBtW5SE8dyJZkuBH_3IXmLm9CNrq97sc_VvZx7_LMOYB5zSGD09W5yNZ6Si-F4vph_nnTIfDQZXS_I_-Tj7PaGGKvSLfnyaTQbkQuzelplkrhxRklESZ-SuNMhV9Oha2au-Z5wxjpAoVASp2KHBpJvEMGSQqlVisYo7Y4OfmAsv0PCKGRFWVl3vKSQKo2QHMBmNkdIYCHuc5yhkKi7DChItCLLva1P98E_V-UW90DhWuXVrjAJafJQ0oR278dKFDaze6dlZuyK8VaGrYxa2WvlJQUKx6rfNt61ctDK-Cg5c3JvfQalJepVWlhXaNwpi78qKawACvNSuPhd1uWMdRkRhSQhUfYBtYFlTUFVtoVlrNggJPwZ3fEQElbTtwHm_w7gqAH8aqb8t0xblFXh96M8wbisX6A-VYEqu-HZ4MtRwrMo4d_83hmaUhUGX7WJnW0KuMuOcoPNhxpV6RTvtEr9bFPeeiN_INHYphs2xbjwLe42aBS74-187sTf6sTPncI_OkUnTuw005LCOlfuLkMC94KFstcPg4gP0qB3KddBHPNBgDxmTGIU94UDus7FxjjY8wf15G0X-9KhWovcIIUbscUhWtS7rMiMzdKfnbr-70cAAAD__3ZSy3Y=
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL) SELECT * FROM stock WHERE s_w_id IN (0, 3, 6, 9) AND s_i_id = 100;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzklN9OIzcUxu_7FEfnCipHsWeSLIxUqW2gKtrCrgLaXlRR5NiHYDEzHmyPIEJ5rL5An6zyODCbwLbs9rI3cP7Yx99n_zKP6O9KLPDy9LfT6RV8D7_MPpyDD1bdwu-_ns5O4cAv7hdGw9kFHHAGOYMJg-PDQ_jp4iQ2TWz-AILzQ2RYW00XsiKPxR-Y45xh46wi762LpcduwZl-wIIzNHXThlieM1TWERaPGEwoCQu8ksuSZiQ1uSFHhpqCNGU3tlP3Y_d30dzSGhlObdlWtS8g6WGQRMf_d62sgwnrGGvjw4KLPsz6MO_DUR-OGTJ8ziZ9410fHvXh8XMoeAzXodNgnSa3UHWIiaPKBnrKtAwSGV42Msof8qHgfMhB1hoysOGGnEeG7z9BvDhfQC1S6mhlbNxSWiXLVAumogJEtd3h7L0HTcpq0gXkqbhcB_LgSOoCjifv4OdUXs0-TkHJsvQFbE9opHFPK-Pm80_TKfhADSjb1gEO6CEMTR0OC-DdE6UFRLcvF-TDOKGSD1BRZd0aZBl1hygs4_DeRBn-rgTVtFsbk6O__oxGljKoG_Jg29C0IanrnD0VcpxvGKZsC5MPckVYiM_oOzvBgm_YtwEo_j8A5gnAXebyf2NuJHh6rRfYiZfY5WL8RuzEf8ROdC_3VdiNRm_ETrwZO_FF7Hra2rp7ItI7pM03r4B5YQe2GWa7SNIDqTYYW29tjJOLPW-vW8v2rY2-aC3bs5Z9zS9qRr6xtac9i6-fxPdOGoh4F6RXlC7O29Yp-uis6tam9EM3qCto8iF1s5Sc1V1LxBMcyer5g_D5JPGtk8T-pOwfJ-U7k_iupjnD69LGzwcWeJ2J0fJoORlwqcaDkZxkg6NrmgwymR3TcqyVXI4xbpArHy_78sbed2Ov1k28qmtZemJ4Lm_phAK5ytTGB6O2nc3mu78DAAD__yZKlc8=
```
</details>

---

### Lookup Join

#### EXPLAIN

```sql
EXPLAIN
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER LOOKUP JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> SELECT ol_o_id, ol_number, ol_i_id, s_quantity
                                 -> FROM order_line
                                 -> INNER LOOKUP JOIN stock
                                 ->   ON s_w_id = ol_w_id AND s_i_id = ol_i_id
                                 -> WHERE ol_w_id = 0
                                 ->   AND ol_d_id = 1;
                                          info
-----------------------------------------------------------------------------------------
  distribution: local

  • lookup join
  │ estimated row count: 47,308
  │ table: stock@stock_pkey
  │ equality: (ol_w_id, ol_i_id) = (s_w_id, s_i_id)
  │ equality cols are key
  │ pred: s_w_id = 0
  │
  └── • scan
        estimated row count: 30,213 (1.0% of the table; stats collected 14 minutes ago)
        table: order_line@order_line_pkey
        spans: [/0/1 - /0/1]
(13 rows)

Time: 2ms total (execution 2ms / network 0ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER LOOKUP JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> SELECT ol_o_id, ol_number, ol_i_id, s_quantity
                                 -> FROM order_line
                                 -> INNER LOOKUP JOIN stock
                                 ->   ON s_w_id = ol_w_id AND s_i_id = ol_i_id
                                 -> WHERE ol_w_id = 0
                                 ->   AND ol_d_id = 1;
                                          info
-----------------------------------------------------------------------------------------
  planning time: 441µs
  execution time: 169ms
  distribution: local
  plan type: generic, reused
  rows decoded from KV: 59,670 (11 MiB, 41 gRPC calls)
  regions: local

  • lookup join
  │ estimated row count: 47,308
  │ table: stock@stock_pkey
  │ equality: (ol_w_id, ol_i_id) = (s_w_id, s_i_id)
  │ equality cols are key
  │ pred: s_w_id = 0
  │
  └── • scan
        estimated row count: 30,213 (1.0% of the table; stats collected 15 minutes ago)
        table: order_line@order_line_pkey
        spans: [/0/1 - /0/1]
(18 rows)

Time: 171ms total (execution 170ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER LOOKUP JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyUkm9r2z4Qx5__XoW4Ry3IJLLT34Kg4NJkzF1qd0nGBiMYxTp3WhzJtWSyUvLeh5z0XyClfSJOX52-p8_pHsDeVcBh_PNmcpGk5GSUzOazb5NTMhtPxpdzYqrc5EpSH-h2vcSmC1Wn2fyuFdopd08-T7NrYhqJTV4pjSRJ0_GUTLLs6_cbcpUlKbHOFCuSpeTE5ptcSXLujXx0Si7SkZfVk6w6-ceX8XRMTvZp5Jz096mmyuVOYadAQRuJqVijBf4LIlhQqBtToLWm8dJDl5DIv8D7FJSuW-flBYXCNAj8AZxyFQKHuVhWOEUhsen1gYJEJ1TV2T6zxc9hXq_wHihcmqpda8tftUs-BpsjDQQKs1r4a72A9Vjg1xAWWwqmdc-PtE7cInD2gioZAe9v6fvBrozSey72mqv7lrhbH2kmxqzamvwxShOjOYkjGp8BhSwl8Sf_C5zzJJ0PX4Lbp5HYHIyGv9g6TmJG4wGNz2g8PMoYHjCyjzCmJjB1L3yFd6xQdFAo_EihKdraaIvvqtQ_qBSw7YICylvcjaY1bVPgTWOKLne3zTqjTpBo3e6U7TaJfjyyrkGxfpqFl07sTafwuBM7dArfdIreetOCQlkZPw_AoRzKYTiIMCijYhkMSiaD4f_FIIiWQsqzpexj5CezrMSt9c2e_TabznZ-X_tWlaKySOFarHCEDpu10so6VexPttv__gUAAP__ooaOxA==
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER LOOKUP JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyklF9u4zYXxd-_VVzwKQHosf45GQkYwF8dF_VMIgdOOn0oDIOWbjysKVIRKThG4GV1A11ZQUp2HMdxG_RFoA6vDu8hf9Qz0Y-CJORueD0c3IMSMzXjObUDWRdzrNyQO03PHmsmDTdr-HkyvgFV5VjNBJcIozQdTuB6PP726y18HY9S0EZlSxincKZnqxnP4Ys1sqNz-H96ZWW-k7mTf_tlOBnCWVsGX8BrS5WY5Y3inxNKpMoxZQVqkvxOQjKlpKxUhlqrykrPrmCUP5HEo4TLsjZWnlKSqQpJ8kwMNwJJQu7ZXOAEWY5V1yOU5GgYF872JVv_ZTgrl7gmlAyUqAupk1fblW8Hq3c2kFByVzL7Wbfjd_2OfQaEkm_fwTasE5B-81rhgitbKFTGRKMZXmAC_mWh2xq10pBjpnLMEwg9Gka9Zma-NqihQpYnEHwK4Yb_1EwsJrcDyJgQOoF2pZLxalu787j5PhiANlhCpmpp4AyfTJdLc76t6YYejcN4V4q4fFvqd-0aBXuCAgtVrYEJG8egaytq29KPArKybuNFLt2cmewHalC1KWtjFyWUuLwvimt1uqGkkdoD1oYtkCT-HhGjK5J4G_rvofiquGyZ8F8z4ZDuu-eWhGullnUJfyguQckE-iHt2y0cp9C_tAQnSTJK7z_vQ6N312l1cK3shzZe36f9iPZ7tG8_dM268947o0bUhgnR7l3gbdHY0URBBhRk-E9UXVwcpyqIaRgcoSr-5B2nKvLeYrUzOYGV567fCZgak-7Oq9aYgzYVsgIrQgk-YVYbruT2nnixi3QcPz84St9l7zh-8QfxCw7w8z-CX6o6qnT_hT3yDuOFn__6U7_pP4wa9T8HCA8CBB8JMEFdKqnxVYL3VvIOVur4myklmC-w-ZNrVVcZ3lYqc7XN69gZOSFHbZpZv3kZye1UQ8fu-u87-Sedgved_EOn4KRTeKqnKSUPQtlfAElIdIlx6IVBJ76IsBNhHHXmXvzQYYEX97I49OKePcQHwRbabvbdD7Vytvfr0m7VAxMaKblhS7xCg1XBJdeGZ-3MZvO_vwMAAP__Uy1-7w==
```
</details>

---

### Hash Join

#### EXPLAIN

```sql
EXPLAIN
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER HASH JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> SELECT ol_o_id, ol_number, ol_i_id, s_quantity
                                 -> FROM order_line
                                 -> INNER HASH JOIN stock
                                 ->   ON s_w_id = ol_w_id AND s_i_id = ol_i_id
                                 -> WHERE ol_w_id = 0
                                 ->   AND ol_d_id = 1;
                                          info
-----------------------------------------------------------------------------------------
  distribution: full

  • hash join
  │ estimated row count: 47,308
  │ equality: (ol_w_id, ol_i_id) = (s_w_id, s_i_id)
  │ right cols are key
  │
  ├── • scan
  │     estimated row count: 30,213 (1.0% of the table; stats collected 11 minutes ago)
  │     table: order_line@order_line_pkey
  │     spans: [/0/1 - /0/1]
  │
  └── • scan
        estimated row count: 106,300 (11% of the table; stats collected 4 hours ago)
        table: stock@stock_pkey
        spans: [/0 - /0]
(16 rows)

Time: 4ms total (execution 3ms / network 1ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER HASH JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> SELECT ol_o_id, ol_number, ol_i_id, s_quantity
                                 -> FROM order_line
                                 -> INNER HASH JOIN stock
                                 ->   ON s_w_id = ol_w_id AND s_i_id = ol_i_id
                                 -> WHERE ol_w_id = 0
                                 ->   AND ol_d_id = 1;
                                          info
-----------------------------------------------------------------------------------------
  planning time: 808µs
  execution time: 43ms
  distribution: full
  plan type: custom
  rows decoded from KV: 130,314 (35 MiB, 6 gRPC calls)
  DistSQL network usage: 3.0 MiB (321 messages)
  regions: local

  • hash join
  │ sql nodes: n1, n2, n3
  │ regions: local
  │ execution time: 8ms
  │ sql cpu time: 11ms
  │ actual row count: 30,314
  │ estimated row count: 47,308
  │ equality: (ol_w_id, ol_i_id) = (s_w_id, s_i_id)
  │ right cols are key
  │
  ├── • scan
  │     sql nodes: n1
  │     kv nodes: n1
  │     regions: local
  │     KV time: 14ms
  │     KV rows decoded: 30,314
  │     sql cpu time: 7ms
  │     actual row count: 30,314
  │     estimated row count: 30,213 (1.0% of the table; stats collected 11 minutes ago)
  │     table: order_line@order_line_pkey
  │     spans: [/0/1 - /0/1]
  │
  └── • scan
        sql nodes: n1, n2, n3
        kv nodes: n1, n2, n3
        regions: local
        KV time: 54ms
        KV rows decoded: 100,000
        sql cpu time: 20ms
        actual row count: 100,000
        estimated row count: 106,300 (11% of the table; stats collected 4 hours ago)
        table: stock@stock_pkey
        spans: [/0 - /0]
(41 rows)

Time: 45ms total (execution 44ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER HASH JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJy8lVFvozgUhd_3V1j3KZWMgg2EDFIlqmlWzahDZpNKu9IqQiRcGlSCM9ioW1X57yuTTlNIyZTMtC-RY5uPe865No8gv2fgweifb9cX44D0Lsezm9lf12dkNroefb4hIgtFmMZUD_JyvcCiGqbVnAy_l1GuUvVA_pxOvhJRxFiEWZojGQfBaEquLmZX5MtkHBCpxPKOTALSk-F9mMbkXGP06IxcBJd6On2eTqvpv69G0xHpPW0j58R82iqyMN7NsDOgkIsYg2iNErx_gQEFDhQsmFPYFGKJUopCLz1WG8fxf-CZFNJ8Uyo9PaewFAWC9wgqVRmCBzfRIsMpRjEWfRMoxKiiNKvwe4X-fhhu7vABKHwWWbnOpVczLf4xuG-xESjMNpF-rG-wPjP0L4f5loIo1VOR-9oWD2QVyVW9Kt-ivgPz7ZyCVNEtgsdeiB9fgmdu6Wn6Wf1NVYx-9XugWj53xX2jO15INI2-2WecM5dEeUwYEWqFRUe5nPqsJpc35LJWuXt0mVcJYlyDz_WTP9vyimdXkVx9EWmORd-uV5thonpVQmfnRXq7Ur2qft25k1J5xGfUt6nvUH_YsGGvz2ros2v62NvjtH53nH3XYe5Ahzp0Ladr3_40SKtV6AcEOXj_IAc1ffztQfLfHmR1KHWQ3LYt_p6nk7eK_oBQnfcP1fkFfa8UHwhDbPpu04hXS7Ebpbhd-muKciNyiW96k9l4k8F07Rjf4k6oFGWxxG-FWFZ7d38nFag6yDFKtVvluz_j_MeSVAVG6-fP1ttJg3aS3Y1kt5OGTRLroI6_JLFupEE7yelGsttJn5ok3iSZL0luu0-MN1HWqUZZ3UhHjHK7kY4YxQ7Ss0926qA5nVOdOvD8OOmIU4NupGNOHZziwclOHXSCexQ1rKHM-tUyp5BkQn8TwQNEhkkytA2-sE3DtvCTEbGlZTiuu3Btc2Elib6Bkyy6lfrOnK3EfYW9edjoGy-JMokUvkZ3eIkKi3Wap1Kly6eV7faP_wMAAP__iuZfGg==
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER HASH JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzEmN1O4zAWx-_3KSxfgeRS20mcD2mkzjKsYGaBEYxmL1aoMomBiDTpxO4WFvFY-wL7ZKt89COJ4zZMNXuDgu3aPr_-_-ec9A3KXwkM4O3Z389Of4AsmWbTOELFQ7qY3Yu8fIzLMTn9teCpitUr-NvN9SXI8kjk0yROBbi4ujq7Aeefb8_B1-uLKyBVFj6D6ytwJKfLaRyBT8U2xdMx-Hz1pRiO18NxOfyP87ObM3BULwOfAK6XZsk0qkbIMUQwzSJxxWdCwuCfkEAEKUTQgncIzvMsFFJmeTH1Vi68iF5ggBGM0_lCFcN3CIZZLmDwBlWsEgED-IPfJ-JG8EjkYwwRjITicVJuv4lwsnmczp_FK0TwNEsWs1QGDWjR6mHZgxEieDvnxcfGIzImo-JvEcG3n6C4sAxASqp_c_EYZ8XCJAt5Uo2peCYCQOyZrNdkSwkiEWaRiAJgYWQRu5q5f1VCglzwKAD0xAKX8V-riceb76cg5EkiA1CfNOdxvlq73uPy5-kpkErMQZgtUgWOxIsax6k6Xq0ZWxh5LlsvFeK5u5SMizNm_AXMxCzLXwFPinCUKK9l19eSvxIQzhd1eKyM7p6r8ElIkC3UfKGKQyGCZbybkfKqd-8IVkPV9776Xu9fwROXT81vdGKhiQPv3u8QlIo_ChiQLeFcfIEBfkcf0w5pnlRaYFL-7ShGrh21bDlrSx54NMZjQilxAU8jQECmnkTekgoCKd0lF8fRy4VR5DOskQvWq8XqqmW9hUEt1Zoxc5CDqVkt7tjtVQvBWrEQqlULo2211FcdphaKJqShFtpSC-lVy2brRVomDxE1Nr8rPrlriUZy51w-fc3iVORju3nbRDyoo1Lgx5_y-PFJHZX3L5LmdUFgQtDERhMHTTyIoHgR4ULFWVqDtEqOPezXCaQJ39KyJ6TNnmCEHdpiv4FqtaDaDahkfwtah7bg2HWIywojeq7ltPL0TuN5et8RikiZN1u-s096jKdJ0-s9DMar1owJRczCH0_Tm2vt9eV3jFdf9cDGs3o18geMx_7fxrO17KmnMR7x2iWy33isAZXubzx6cOOVha8wHrVti_ZXQGuXCSnWu5DayGOaZsk7IXu7cL2HwYXVmjFlCFNidiEtOeqV4J1QrRI8vRKcthLqqx7YhbRXMH_Ahc4hXcg-4MIe9r6u_Lne3i50fgOqhthVNsrmZWO1BasdvuP89z-yE6BDq9FOd9VJNNpefBOi3QrRHZJoboScZ6kUbf1oT8Ktk0akYCKiR1EBlNkiD8X3PAvLtdW_1-VGZRmJhFTVLK3-uUhXU1JxpYVn1Zj06mEuA99K9RTzBWAlZnMQxfIZLCR_FAHAQFNee9j3d1fFDXPBZ-u3mP1jZb2xpkIts_wZJFyJNHwNgOvXF1vNLHmsGmUpElLkMU_if_MtSLbvNj9XxpCLUMT_qvr70iSb-VVSXi2wsVVzXK2YCVnw215kkUGO3EZmD0Nm74-M-XYvMmpARny8C1lR3U3I3D2Q4UGtxDYyr42MDHAUNTjKcQ3pmJKPGQrjnmzWcRTFyKdWM1YyLFbWG-sgR9Xv7np9MOwZ9UEx8nxs0IeD6W59OEzDzLE1zIrDGsycYczs_ZmZLOUwAzPHo2ZmBBHbNTLz9mBm65h1Xo3qwxrM_DYz2maGt5m5h8nczDIwozt0VhegfmYW2ScP0Q9XO0Lb0KwPJqKu0KjXC41gU_J2zMnbRpiZdObvITOiRdb5obQ6qkHMGgZsQDbzcL_KfGOxIzt4EctU63z_gLyKoxq83GG8-jNZu9J5hy90bO_O0UK-67Ss1Klz9qHyj0kZzNQ6Wtj-vT7Iomy3OGxt67hXH0Q6vaNzsPzj-f29IzFBs8yFzkMWZgZmFOPdzEo8u398qM5qIOtkbDOx_gTUNlT9e89BHUWwr7eULlTqtbogNizUIV0QI_3iMBUnavs7xEGN72L7iUPXONJO41id1fRT5_WVDU1C6606lc41buU1tsLNd-o7BB-SbDmNIxhATDgOQ0ZHnud6I5tQZ8QjzEfEtikmvvvA7u9h8QH-KGHwBm-fsmW57Y_XuZAweOCJFAhe8mfxRSiRz-I0lioO65n397_8LwAA___sgUQR
```
</details>

---

### Merge Join

#### EXPLAIN

```sql
EXPLAIN
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER MERGE JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> SELECT ol_o_id, ol_number, ol_i_id, s_quantity
                                 -> FROM order_line
                                 -> INNER MERGE JOIN stock
                                 ->   ON s_w_id = ol_w_id AND s_i_id = ol_i_id
                                 -> WHERE ol_w_id = 0
                                 ->   AND ol_d_id = 1;
                                            info
---------------------------------------------------------------------------------------------
  distribution: full

  • merge join
  │ estimated row count: 47,308
  │ equality: (ol_i_id, ol_w_id) = (s_i_id, s_w_id)
  │ right cols are key
  │
  ├── • sort
  │   │ estimated row count: 30,213
  │   │ order: +ol_i_id
  │   │
  │   └── • scan
  │         estimated row count: 30,213 (1.0% of the table; stats collected 16 minutes ago)
  │         table: order_line@order_line_pkey
  │         spans: [/0/1 - /0/1]
  │
  └── • scan
        estimated row count: 106,300 (11% of the table; stats collected 4 hours ago)
        table: stock@stock_pkey
        spans: [/0 - /0]

  index recommendations: 1
  1. type: index creation
     SQL command: CREATE INDEX ON tpcc.public.order_line (ol_w_id, ol_d_id, ol_i_id);
(24 rows)

Time: 3ms total (execution 3ms / network 1ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER MERGE JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> SELECT ol_o_id, ol_number, ol_i_id, s_quantity
                                 -> FROM order_line
                                 -> INNER MERGE JOIN stock
                                 ->   ON s_w_id = ol_w_id AND s_i_id = ol_i_id
                                 -> WHERE ol_w_id = 0
                                 ->   AND ol_d_id = 1;
                                            info
---------------------------------------------------------------------------------------------
  planning time: 848µs
  execution time: 62ms
  distribution: full
  plan type: custom
  rows decoded from KV: 130,369 (35 MiB, 6 gRPC calls)
  DistSQL network usage: 3.0 MiB (279 messages)
  regions: local

  • merge join
  │ sql nodes: n1, n2, n3
  │ regions: local
  │ execution time: 11ms
  │ sql cpu time: 13ms
  │ actual row count: 30,369
  │ estimated row count: 47,308
  │ equality: (ol_i_id, ol_w_id) = (s_i_id, s_w_id)
  │ right cols are key
  │
  ├── • sort
  │   │ sql nodes: n1
  │   │ regions: local
  │   │ execution time: 7ms
  │   │ sql cpu time: 7ms
  │   │ actual row count: 30,369
  │   │ estimated row count: 30,213
  │   │ order: +ol_i_id
  │   │
  │   └── • scan
  │         sql nodes: n1
  │         kv nodes: n1
  │         regions: local
  │         KV time: 15ms
  │         KV rows decoded: 30,369
  │         sql cpu time: 7ms
  │         actual row count: 30,369
  │         estimated row count: 30,213 (1.0% of the table; stats collected 17 minutes ago)
  │         table: order_line@order_line_pkey
  │         spans: [/0/1 - /0/1]
  │
  └── • scan
        sql nodes: n1, n2, n3
        kv nodes: n1, n2, n3
        regions: local
        KV time: 83ms
        KV rows decoded: 100,000
        sql cpu time: 30ms
        actual row count: 100,000
        estimated row count: 106,300 (11% of the table; stats collected 4 hours ago)
        table: stock@stock_pkey
        spans: [/0 - /0]
(50 rows)

Time: 65ms total (execution 64ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER MERGE JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJy8l99u4jgYxe_3KazvigpHwU5C0kiVMpqyu4xamIVKu9IKIUMMRA0xYxt1q4p3Xzm0hYQmajodbpDjPz_7nPM5EU-gfqQQQu-f7zdf-gPUuu6P78Z_3Vygce-m9_UOiXQqpkmMTSPbrmdc5s0k71PTH1uW6UQ_ot9Hw1skZMzlNE0yjvqDQW-EbnujP3ro27A_QEqL-T0aDlBLTR-mSYyuDMe0LtCXwbXpTl67k7z77z97ox5qPU9DV6jzPFWk03jfQy4AQyZiPmBrriD8FwhgoIDBgQmGjRRzrpSQZugpn9iP_4OwgyHJNlttuicY5kJyCJ9AJzrlEMIdm6V8xFnMpd0BDDHXLElz_EFidGhON_f8ETB8Fel2namw4Fr80nio8BEwjDfMLLMtYhPL_FKY7DCIrT4cUmm25BCSI1X9awg7O_x-YWMhNZc2KWqKvHZpu8OK2SNaMbUqL8CRA5Pd4VS0dCrS5FTHdtPiTnnVRPnvicnqtQofStV45GjHsjs2oZT4iGUxIkjoFZcN5RIc0YJcpySXVso9oLdZXjA8LsAnZuXLlLcmQETaOKLt_f5l6265XPJvIsm4tL3iupQvdCvy2jhy2hdXMlmudOuZZS7NcKtDZJS52MQZVBacW9LqFbSS90frfna0tu8Rv2sCDnzHK1-Znw7VrRR6xlD984TqF7TS94fqfHqo-WU1oVLXdeivvLVOpegzBtw9T8Ddn9D6hoKBsMTGDsqmvHkUr3SUoEmtjbjaiEzxd-3UKe1kEXN2Hi_5XqgSWznn36WY53P3j8MclHfEXOn9KNk_9LOXIaUlZ-vXD-4xiZRJ5JjkFEjkmESakfxqkteM5FWTLssk2kAdPSbRZiS_mtRtRvKqSeQkPKe2DIKa8Jwyyv2oU24zUo1TQTNSnVMn8XkfduqkOrsfderE83pSjVN-M1KdUyfX2P-wUyeVENSiLuveUhMMi1SYTy2E4C-YHwQLanXZomO5M0YsRimxGPPIjDmXjheYPzqLlC2Vef2OV-Ihx949bszLc8FSxTHcsnt-zTWX6yRLlE7mzyO73W__BwAA__-7MqFe
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
SELECT ol_o_id, ol_number, ol_i_id, s_quantity
FROM order_line
INNER MERGE JOIN stock
  ON s_w_id = ol_w_id AND s_i_id = ol_i_id
WHERE ol_w_id = 0
  AND ol_d_id = 1;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzUmNtu4zYTx--_pyB4lSB0zJOoA7CAv2bTNrtNskgW24siMBSLcYTIklek66RBHqsv0CcrdPBBJ8bKGgF6Y8jkeMj5c34zlJ-h-h5BD16f_nZ68hUk0TgZhwHKHuLF7Fam-WOYj6nx94Uf61A_gZ-vLs9BkgYyHUdhLMHZxcXpFTg_vfrlFHy6PLsASieTB3B5AQ7UeDkOA_Ah85M9HYL_X3zMhsP1cJgP__7r6dUpOCjNwAeAS9MkGgfFCDmECMZJIC_8mVTQ-wMSiCCFCDJ4g-A8TSZSqSTNpp5zw7PgEXoYwTCeL3Q2fIPgJEkl9J6hDnUkoQe_-reRvJJ-INMhhggGUvthlLvfhDjaPI7nD_IJIniSRItZrLyKasHqYdmhI0Tweu5nPxsOyJAMss8sgs_fQLZh5YGYFF9TOQ2TzDBKJn5UjOlwJj1AyEyVNslSgUBOkkAGHmAYMeEWM7dPWiqQSj_wAD1m4Dz8qZiYXn05ARM_ipQHypXmfpiubNc-zr-dnACl5RxMkkWswYF81MMw1ocrmyHDyHXp2lTKh6YpGWZrzPxHMJOzJH0CfpSFo2W-LV5uS32PwGS-KMPjeXS3vp7cSwWShZ4vdLYoRDCPdzOSb_XmBcFiqDxgpf2phB7Zyoizj9DDL2j3pLhOUi3TfPNb-TCyjiCC8lFOFjpM4nK_Tr7f9hjJsd0ao_MjMW62efsE7n11X98lGjF487KRgtakIH2k2OaDVlfKMR_lnw0q1LpsLGvlYwsBPBjiIaGU2MCPA0BAou9l2hMHJtpxEBS5ArfggNtpYE0a1i4MNBQ2Q2EhW1hmGuyh3Z0puEeiCFpPlHKn_RKFoBGtJAqrJQrtTJSN60Wc10YZVJzfZL9cmbQZwBE5QiN6VKxfT7pzmU7lpySMZTq0qr-L5J0-GFlHaMSODj-k4fReH5S-sv5wmamRRcZRBoLTAiw1AMsYBp_zc8jms7PQcjYHQagewEL5U-kBDJrHRFuPibj1YyIYYcvurFm8pr9V0Z_sDirfN6hD2yK2yHB1bGbVOhZ9DdEOQglFxBZNQvlxB6ItDWvtw4BoYTMkFAkh3t6wNtva6fAbjJZb3TOjvDNH3pFR-z_AKGs9JtrouQQjxujOjNoV_enujLK9M5p30oxRyjmj3S2VvXrDdNuBpRw5gjeBdY7JzsCufRiALWyGVCDCsRlYml9K2hPFOaatwNrtmWDVM6Hc6p6BZZ0J847AincFlu8R2GZTdZHr1K8-3byKH5C_RdSLZJDMh05Vzro4wv3nb9WITzjFaD1Cy-n5qmPVQnT6lKQrqeZJrGQ901pXwrWVBiTTRAZTWQiokkU6kV_SZJLbFl8vc0f5QCCVLmZJ8eUsXk0pnUp_tn5T2_ZE6p7ItidW8UTyverWYyC2IUktR7zp5me3HyIhXXe_7VBJv1DtzlBjqZdJ-gAiX8t48pS9EFjFxlYzSz_Uqz0XsAZSyTT0o_Avf1skTqo_zINI5USGf2Y6FbRtpld9YDXPXKvUcWUxkyrTb9soh7ghmd1B9rZiVj_FrB6KCdKtGDEoRrEwKlZeKLol49jdm2Sr28u2Zm5dM9oDKGoCihuA4oK_BShCRTtRvEEUxchhtfyg_WK1O2PtRVQpRHt-MEKN-UEJwsQy5IeF-ev5YeE2zRqtpFysopnop5nVQzMDU8RUhRjDr2lGflwzTts0a7wRlItVK3ejSzFjv3P2U7q5sRBx_lohyjqQoXZT_Lpo1On1V0dFNFYXjb-xEjVFcw3VG7NiriPXbKNqHGEqDKK5Yofi3QZng81ipYpivJ9gPcqZXQ97SzAmsEkwYe53HGHM30swzKuCOf0E665ljV5XStLxioPf1uxwe68TzUgJr6UGabQ6a18VyJQb3FS2KTVfHl-9CjHq7FCBRK8_ciqiNe6PYm8ViHVXIEGMFcg1VyAHMcvU6ygmO4hmt4nG66IVa1U0axRts2TdNaiBlGtCirO3IeV2vJA18sNBlLBqqHa_UHvdhLqREpYxO4gw34UcRF1TgyLuDq8XlLWlR-PKXaxVRarxEmv3rUNrV4125xhduaY_EW4QvIuS5TgMoAcdQu7cu0AOnIDgAZfkbuBQnw2EbwmHO4w6ef24i_ypgt4zvL5Plrnbr09zqaB350dKInjuP8iPUst0Fsah0uGknHl5-d-_AQAA__9RH83e
```
</details>

---

### Cross Join

#### EXPLAIN

```sql
EXPLAIN
SELECT c_id, c_last, s_i_id, s_quantity
FROM customer
CROSS JOIN stock
WHERE c_w_id = 0 AND c_d_id = 1
  AND s_w_id = 9 AND s_i_id <= 100;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> SELECT c_id, c_last, s_i_id, s_quantity
                                 -> FROM customer
                                 -> CROSS JOIN stock
                                 -> WHERE c_w_id = 0 AND c_d_id = 1
                                 ->   AND s_w_id = 9 AND s_i_id <= 100;
                                 ->
                                         info
---------------------------------------------------------------------------------------
  distribution: local

  • cross join
  │ estimated row count: 488,191
  │
  ├── • scan
  │     estimated row count: 2,928 (0.98% of the table; stats collected 1 minute ago)
  │     table: customer@customer_idx
  │     spans: [/0/1 - /0/1]
  │
  └── • scan
        estimated row count: 167 (0.02% of the table; stats collected 4 hours ago)
        table: stock@stock_pkey
        spans: [/9 - /9/100]
(14 rows)

Time: 4ms total (execution 3ms / network 1ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT c_id, c_last, s_i_id, s_quantity
FROM customer
CROSS JOIN stock
WHERE c_w_id = 0 AND c_d_id = 1
  AND s_w_id = 9 AND s_i_id <= 100;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> SELECT c_id, c_last, s_i_id, s_quantity
                                 -> FROM customer
                                 -> CROSS JOIN stock
                                 -> WHERE c_w_id = 0 AND c_d_id = 1
                                 ->   AND s_w_id = 9 AND s_i_id <= 100;
                                         info
---------------------------------------------------------------------------------------
  planning time: 247µs
  execution time: 8ms
  distribution: local
  plan type: generic, reused
  rows decoded from KV: 3,100 (211 KiB, 2 gRPC calls)
  regions: local

  • cross join
  │ sql nodes: n3
  │ regions: local
  │ execution time: 3ms
  │ sql cpu time: 3ms
  │ actual row count: 300,000
  │ estimated row count: 488,191
  │
  ├── • scan
  │     sql nodes: n3
  │     kv nodes: n1
  │     regions: local
  │     KV time: 3ms
  │     KV rows decoded: 3,000
  │     sql cpu time: 615µs
  │     actual row count: 3,000
  │     estimated row count: 2,928 (0.98% of the table; stats collected 1 minute ago)
  │     table: customer@customer_idx
  │     spans: [/0/1 - /0/1]
  │
  └── • scan
        sql nodes: n3
        kv nodes: n1
        regions: local
        KV time: 2ms
        KV rows decoded: 100
        sql cpu time: 59µs
        actual row count: 100
        estimated row count: 167 (0.02% of the table; stats collected 4 hours ago)
        table: stock@stock_pkey
        spans: [/9 - /9/100]
(38 rows)

Time: 10ms total (execution 9ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
SELECT c_id, c_last, s_i_id, s_quantity
FROM customer
CROSS JOIN stock
WHERE c_w_id = 0 AND c_d_id = 1
  AND s_w_id = 9 AND s_i_id <= 100;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJycUl9r4z4QfP99CrFPCchYctI_MRRSmvxoSpv04sAd3AWjSptW1LFSSSYtJd_9sNM2jmnu6L3Y1ux6dmZWr-CeMohh-OP2-nw0Jq3BKJkl367bJBleDy9mRKZaUSLTTDhPiUt1dXbpUyFyr_0L-X86uSGycN4s0ZKL6SRJyNVkNCbOG_lIvl8Op0PSarVkuk61ImeEtcn5eEBaMlVbgLffEPfe0tsh5Tzyq2CsI88IZ6wNFHKjcCyW6CD-CR2YU1hZI9E5Y0votWoYqWeIGQWdrwpfwnMK0liE-BW89hlCDDNxl-EUhUIbMqCg0AudVbTvjvrvH6lWz0DhwmTFMnfxRzDq7b2uBQUUkpUou0IW8iBkYQTzDQVT-J0Y58U9Qsxr6kcDiNmG_psBvm-gir9fPdPVI77Ute_WuG6ss6a8F4S9kDN-UHnUUM4PKt8JLnJjFVpUe2Ln5Z9_a_nE_qVwD1dG52jDaN_9pPAx6XPa79L-Ee2fHDTRaZiIvhL_FN3K5A6bZj6dxBqTAl5aQnWP24icKazEW2tk1bs9TiqiClDo_LYabQ-jvCrxcoJFsfy4PXUm_gWmqM7Em0zRH5k6e0xsX9OcwiIz5V2DGDq96FR1F71ACcGC7vFRJzg9YRjc8UW3e3J0vDiV5TIXmbh3ZdjJg1lXtLOXVRnVQmQOKdyIRxygR7vUuXZey7fKZvPf7wAAAP__ZUSPtw==
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
SELECT c_id, c_last, s_i_id, s_quantity
FROM customer
CROSS JOIN stock
WHERE c_w_id = 0 AND c_d_id = 1
  AND s_w_id = 9 AND s_i_id <= 100;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyklFFu4zYQht97igGfHICGSGndrQQs4NZJsdlt4oUdbB9aQ6DJsUNYEhWRgm0EPlYv0JMVlOTEdrzZpn1JzJnxP8P_4_iR2IeMJGR69dvV6A5kqhUFmWbCOgo21c3Zpg-1KJx2W_h1Mr4BWVtncqxgNBlPp_BpfH0L1hm5gt8_Xk2uoNfryXSdagUfgF3Az7eX0JOpagP8oovYfUn8HPH94M-asUh-AM7YBaGkMApvRY6WJH-QiMwoKSsj0VpT-dBjU3CtNiRhlOiirJ0PzyiRpkKSPBKnXYYkIXdinuEEhcIqYIQShU7orJHd32i4_5BqtSGUjExW54VNnoxR3f_1gVGEkmkpfFXAAt4PWBASSj5_BT-YTaDg7bHCpTa-LDNSZG3M6RwTiHLblZi1BYXSKFQJRJQx1ibmW4cWKhQqAf7-J_isf2kTy8mXEUiRZTaBrk8pdLWv3UvcfB2NwDosQZq6cNDDjQt04S66kuC4EHH1spAHvkEuNpBjbqotiMzfxPlRwwHrZrIPGciy7m42iPnff_nLzYWT92jB1K6sXQIRoaS57VOgGWC2o6SNdBCtE0skCT-gfn1JEraj_w08PwbfPNth8zctV7g9ZP78_Ncna3BAPO4HccAZfyNxfp44P8c7iv41bv492JyxgP8f0N_iHJ3HzE8x81cghyeQ-TchP7OtC1MprFAdcZ35b36v5MxL-Sjs_SejC6yaHT54KGM__JDT4Ts6HNDhe0IJblDWTpviaIvP28bZ3jef9945zEtQ2q6gtmKJCTB4aWsreWpqGL_cHsZe3Z_oxNrwLfszQVuawuKpxWc7sZNOfe6NRrXEFpw1dSXxS2VkU9sex41QE1BoXZsN28N10aS471ChyJ_W_1CJv0EpPFTip0rhq0rRkRI7nmlGySIz_seCJCRikZBq8WNfxTLuv1tE837MokE_jtg8UotwMOD-ES0ysbTe7Om9WTeyd9vSW7UQmUVKbsQKL9FhletCW6dll9ntfvgnAAD__2-Zcvc=
```
</details>

---

### ORDER BY

#### EXPLAIN

```sql
EXPLAIN
SELECT s_w_id, s_i_id, s_quantity
FROM stock
WHERE s_w_id BETWEEN 0 AND 4
ORDER BY s_quantity;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> SELECT s_w_id, s_i_id, s_quantity
                                 -> FROM stock
                                 -> WHERE s_w_id BETWEEN 0 AND 4
                                 -> ORDER BY s_quantity;
                                         info
--------------------------------------------------------------------------------------
  distribution: full

  • sort
  │ estimated row count: 506,400
  │ order: +s_quantity
  │
  └── • scan
        estimated row count: 506,400 (51% of the table; stats collected 4 hours ago)
        table: stock@stock_pkey
        spans: [/0 - /4]
(10 rows)

Time: 2ms total (execution 1ms / network 0ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT s_w_id, s_i_id, s_quantity
FROM stock
WHERE s_w_id BETWEEN 0 AND 4
ORDER BY s_quantity;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> SELECT s_w_id, s_i_id, s_quantity
                                 -> FROM stock
                                 -> WHERE s_w_id BETWEEN 0 AND 4
                                 -> ORDER BY s_quantity;
                                         info
--------------------------------------------------------------------------------------
  planning time: 467µs
  execution time: 282ms
  distribution: full
  plan type: custom
  rows decoded from KV: 500,000 (163 MiB, 18 gRPC calls)
  DistSQL network usage: 5.2 MiB (235 messages)
  regions: local

  • sort
  │ sql nodes: n1, n2, n3
  │ regions: local
  │ execution time: 71ms
  │ sql cpu time: 71ms
  │ actual row count: 500,000
  │ estimated row count: 506,400
  │ order: +s_quantity
  │
  └── • scan
        sql nodes: n1, n2, n3
        kv nodes: n1, n2, n3
        regions: local
        KV time: 410ms
        KV rows decoded: 500,000
        sql cpu time: 86ms
        actual row count: 500,000
        estimated row count: 506,400 (51% of the table; stats collected 4 hours ago)
        table: stock@stock_pkey
        spans: [/0 - /4]
(28 rows)

Time: 284ms total (execution 283ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
SELECT s_w_id, s_i_id, s_quantity
FROM stock
WHERE s_w_id BETWEEN 0 AND 4
ORDER BY s_quantity;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyslF1vokwUx--fTzE5V89mhwAzgC1XtpXNmrTaVZPuZmPMCKctKTJ0Zki3afzuG9BuhRRTTW80cM78_i8ZfQH9mEEI0c_ry7PhiPw_GE5n0x-XX8g0uowuZkQvnhZpQolepNvvx1LkJjXP5NtkfEW0kfEDufkeTaLtLjmPZjdRNCIOORsNiEfGk0E0Iee_ds4ChVwmOBIr1BD-BhcoMKDAYU6hUDJGraWqRi_14jD5A6FDIc2L0lSv5xRiqRDCFzCpyRBCmIllhhMUCSq74iVoRJrV-Npkv_5cFA9YyV_IrFzlOtwJ9tQKCBSmhah2bMdmnseZZTs2DwKPE5En5IRIc49Kw3xNQZbmzZo24g4hdHeyDAcQumv68ThTqQwq22sm6fOvnXKsJec15NyPt8c-vb26tKo93-n1Tuv2_EPbY4fE2bbnH9-e35BjH2_P-ez2rNfrV_d2emhvziFBtr3x43vjnXJvKlIlqDB5T-QdTyNpycIOmtvj0oSkz2jfpX3eaY63zAWHdDFBXchcY0O4S8lpKVluFQWTO9xE17JUMV4rGde7m8dxDapfJKjNZupuHob560gbhWL17w9kl-TuJQUNkrtL8toktpfEuz2xNokf68lvk7y9JL_bk9Mm-cd64m1SsJfU2-dpTuE2k9UvHUIIWCKWPR5YbMkdyzu5PbVOuOdajovC85fxMugtoTog7nR1Kaf38qnGzp6L6krdikwjhSvxgAM0qFZpnmqTxtvJev3f3wAAAP__SvuM5A==
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
SELECT s_w_id, s_i_id, s_quantity
FROM stock
WHERE s_w_id BETWEEN 0 AND 4
ORDER BY s_quantity;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyslt1O60YXhs-_qxjN0Vd1gufPE9tHFEhV1AJbAe2tqkJosBfBwvEEz6SBIi6rN9Arq_yTkDiOd1JxAvKa5dfrXevJzLxh-5zhCF-Pfhud3iB7t7hLE4LsXdr8f57r3KXuFf08vrpA1pn4CX37ZTQeNbnoZHTzbTS6RBT9dHmGJLoan43G6OT3tXcxwblJ4FJPweLoD8wwwRwTLPAtwbPCxGCtKcqltyrxPHnBESU4zWdzV4ZvCY5NATh6wy51GeAI3-j7DMagEyi8Ui8Bp9Oskq-KPK7-3s2eoPz8qcnm09xGa8YWLYOY4OuZLnM86nEpBR941BNKSYF0nqAAGfcIhcUE__oVlWXaCOWsfixgkpry3czEOqtjLp1ChBil0-adwiwsSiA2CSQRYlIRSUW9dP_qwKICdBIhGaCL9KSOT8ZfTlGss8xGyK9DM50Wy9QPjYuvp6fIOpih2Mxzh_4PL85Lc_fDKsljviBBMFwlAzx1JCuPKUzwVL-gKUxN8Yp0VppyVc20Kc0-ZyiezRuPnFcW77WLH8EiM3ezuSs_XFZWuf4I1QXfvhNcx5rxWqcngCO2xsP5GY7YO9kfiWtTOCg8uUnDsfgREwwvEM9davJlybIqudumPFLdPuVn-eQtn3LDJ9sfff7p6FfEl-j7dDgMK_T9TvT599CXvJv8YUBCobbB56obfLEN_kqih_s6xwsEoUL0Ux94waHMM9HJwjBoo9CUui_x_BASGuL9fYgPe4DnR0GnyfBzPLZp9zc88v1pp59N-2C511ech52ci-9u8Up2g86HkijFtkkPwm7Sw23SPzR6UG-SPB5SQgXvh11QT9BDcRdBJwpchW0WlgXvCzw9BIYGeLEP8LJviw-Owk6fsnuL_w8-29CLnT4_7JkigQKSbXe37x3NuDQDM_PUZvZVWdsxJ8eMHIuug4_xf_6220cbDetw27kMt37tPqWEUrrTuWg5V4dMeAx2ZnILG652fYm2vjRgZZ8gmUDdV2vmRQxfChNXufXjVSVUBRKwrl5l9cN5vlyyrgA9Xd1B1pVYr5LaUGJVrVXZOAe3MMUTyrSDPH6NkGJB3fTlykKnrhmIqjhMwEKR6iz9S6_N0Kd8871qPAXEkP65ebVcJiw3n2WGOJIN_suMKVirJxtJzOcH3nbW2ybbbeO9bRO7B8DbSuKzBjCkYucARM8A2JD2DmB1PdnVf7Y6cHv6H4iDDt_1lvntlsnelvm7m0_bSv6hzV8qibaS6lUa9tV0S_BDZsqTHUdYJXwYQCwG_gOFgQQRDPS9hIF__8DUUCul_fK8e8j0xJZbzfWjWVSyN6-zcqN40JkFgi_0E5yBg2Ka5ql1adysvL__798AAAD__1vl1Ao=
```
</details>

---

### ORDER BY and LIMIT (top-k)

#### EXPLAIN

```sql
EXPLAIN
SELECT c_w_id, c_d_id, c_id, c_last, c_balance
FROM customer
ORDER BY c_balance DESC
LIMIT 10;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> SELECT c_w_id, c_d_id, c_id, c_last, c_balance
                                 -> FROM customer
                                 -> ORDER BY c_balance DESC
                                 -> LIMIT 10;
                                           info
-------------------------------------------------------------------------------------------
  distribution: full

  • top-k
  │ estimated row count: 10
  │ order: -c_balance
  │ k: 10
  │
  └── • scan
        estimated row count: 300,000 (100% of the table; stats collected 12 minutes ago)
        table: customer@customer_pkey
        spans: FULL SCAN

  index recommendations: 1
  1. type: index creation
     SQL command: CREATE INDEX ON tpcc.public.customer (c_balance DESC) STORING (c_last);
(15 rows)

Time: 1ms total (execution 1ms / network 0ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT c_w_id, c_d_id, c_id, c_last, c_balance
FROM customer
ORDER BY c_balance DESC
LIMIT 10;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> SELECT c_w_id, c_d_id, c_id, c_last, c_balance
                                 -> FROM customer
                                 -> ORDER BY c_balance DESC
                                 -> LIMIT 10;
                                           info
------------------------------------------------------------------------------------------
  planning time: 787µs
  execution time: 393ms
  distribution: full
  plan type: custom
  rows decoded from KV: 300,000 (169 MiB, 18 gRPC calls)
  DistSQL network usage: 2.2 KiB (7 messages)
  regions: local

  • top-k
  │ sql nodes: n1, n2, n3
  │ regions: local
  │ execution time: 8ms
  │ sql cpu time: 8ms
  │ actual row count: 10
  │ estimated row count: 10
  │ order: -c_balance
  │ k: 10
  │
  └── • scan
        sql nodes: n1, n2, n3
        kv nodes: n1, n2, n3
        regions: local
        KV time: 553ms
        KV rows decoded: 300,000
        sql cpu time: 142ms
        actual row count: 300,000
        estimated row count: 300,000 (100% of the table; stats collected 13 minutes ago)
        table: customer@customer_pkey
        spans: FULL SCAN
(29 rows)

Time: 395ms total (execution 394ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
SELECT c_w_id, c_d_id, c_id, c_last, c_balance
FROM customer
ORDER BY c_balance DESC
LIMIT 10;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJy8lF1v2jwUx--fT2Gdq2eSo8QJpCVX2QqTotHSES42TQg58aGNGuLMNuqqiu8-OUALWUGl6nZDiG1-_xcd_Aj6ZwkRDL5dDz8mV-T_fpJO0q_DDyQdDAcXE5LP7meFoCSfic1z_Vlybewz4yWvciSfx6NLki-1kQtUZDTuD8bk0_edA_1BekGGyWUyIcwDCpUUeMUXqCH6AQwo-EAhgCmFWskctZbKbj02BxPxCyKPQlHVS2OXpxRyqRCiRzCFKREimPCsxDFygcq1LIGGF2WD3_qKt19m9R0-AIULWS4XlY6eYm1D3r8cEyikNbc_cD333PW9c8f1XOa5rOcHhFeChESaW1QapisKcmme_WrDbxAithMw6UPkr-jrM6ZSGVRudz9e3HWAwkTWXyLb7SFlv6Xc3VNmr2_X--vt2lYDl3nhWVOqf2qp3inRNqUG71JqsKfsv75U9i9Gdt2psx3et00sOyXiptzOu5TbOaj8LCiVQIXiT73p6gV7V9KRtRvunx4tTUTigMY-jRmNOzS2f7hhsSjMMbdBy214Sk9j1LWsNO45OaTktZQcZrOhuMF1F1ouVY7XSubN2fXrqAE1CwK1We-y9UtSbbe0UcgXTxfTLokdJYV7JLZL6rZJ_lFScNiT1yYFb_UUtEmdo6TuYU-sTeq-1VOnTQqPks6O9TSlMC-lvRMggizrdXvM7zncy4TTESJ3svmcOxkTGfNYzw-5vdPnJb_RdijTW3nfYCcPtR2pOS81Urjkd9hHg2pRVIU2Rb7ZWa3--x0AAP__ZZasyQ==
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
SELECT c_w_id, c_d_id, c_id, c_last, c_balance
FROM customer
ORDER BY c_balance DESC
LIMIT 10;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJy8Vt1u4zYTvf-eguDVV4CuSOrXujLWSYEgyWbhBAsURRDQ0sQRIolakq6TBnmsvkCfrNCf15ZlrdXu9iaOOMPRnMNzhnrD-kuKQ3x7fnU-v0PRw-YhiQmKHuLmt_6bCm3K36VIRR4B-mVxc42itTYyA4VuFmfnC_Th152Es_PbObq6uL64Q4xignMZw0eRgcbhb5hhgjkm2Mb3BBdKRqC1VGXorUq8iF9wSAlO8mJtyuV7giOpAIdv2CQmBRziO7FMYQEiBmWVtWIwIkmr8m1fs_afh-IZXjHBc5mus1yHW1gtyE0_TEzwbSHKDRa1AovTYGJRi1GLTbmNRB4jD0nzBEpjgi8_o7J3HaKc1Y8KVoksd6cyEmm9ZpIMQuSxrNmi5EajGCIZQxyiwCVT2uxevhrQSIGIQ-QE6Dr5UK-vFp_mKBJpqkPk1kuFSFSbui1x_Xk-R9pAgSK5zg36P7wYK8nNT22ONaWEMnubCvB8mMpci5VvycQLyiCT6hWJtMRjyn4ZbfrSX1IUFesGHrcreEthoifQSK5NsTYhChxMcAV4u1I3e_9OcL3UHLY2YgU4ZDvquDjDIX8npwvkVioDynL3tTFzJ5jgO1lchrUw4QWitUlk3vRen8xRuJc9cFkvWtYFy-hRoLwD1N0Dyk53Av3hTigdYFuMen5lAN5rAP4tA3Cn3wA8IFPmHRqAef0G4IcG2JYYMECdY9mU2A4fNoBrjZa_36sHPu0Koun0VPXTMaJo1G-PVL_j-H_9OdoAjuPVu76nB-w9uPx0D7D_4jaoLTBp74WBy8D-lheYz_vNwAKXsMDucQN1-u3A2KEfvlYZMESTZLGpQ5jtDFvCdqwqZZQpvCNTMjjUSNPwqb5gY4TS-MIZ6Qt7_K3Qfwf-G0c4R4F-xSdVDAriQ3j37z1sfJQTWVjefvZN2dbMJjNOZozMHDIrJ-BVkiXmCDl27f4Oft4_Ew4-AgYYsDsMeGOOegG6kLmGPXTH3kQ7b5qwki-IV1Dzq-VaRfBJyajKrR9vqkLVQgza1FFWP1zkbUgbBSLbfr_sVmKDlby9SqzqtWob52A2Uj2jVBjIo9cQedNmAreRjUhMex0FdSgGDSoRafKH2D08tr-xOhoFESS_1-LeibUzaBv8mTXSbzMy0Fqs9pLcU12wy5TbZYoPMmUf55x2K9nfi3PfZ0c55152nHKH_2DK-T-h3O4S5QwS5R6nnHUruWMpbys53UreYCV_SAb3BD-msrzbcYh9148jT9CJx2A5cag3nSz9mE64iEXguXHkP5Zz4zEVK13OlNsnuanK3r0W5UR4FKkGgq_FM5yBAZUleaJNEjWR9_f__R0AAP__E5Tppg==
```
</details>

---

### LIMIT and OFFSET

#### EXPLAIN

```sql
EXPLAIN
SELECT c_w_id, c_d_id, c_id, c_last
FROM customer
ORDER BY c_w_id, c_d_id, c_id
LIMIT 10 OFFSET 100;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> SELECT c_w_id, c_d_id, c_id, c_last
                                 -> FROM customer
                                 -> ORDER BY c_w_id, c_d_id, c_id
                                 -> LIMIT 10 OFFSET 100;
                                         info
---------------------------------------------------------------------------------------
  distribution: local

  • limit
  │ offset: 100
  │
  └── • scan
        estimated row count: 110 (0.04% of the table; stats collected 14 minutes ago)
        table: customer@customer_pkey
        spans: LIMITED SCAN
        limit: 110
(10 rows)

Time: 2ms total (execution 1ms / network 1ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT c_w_id, c_d_id, c_id, c_last
FROM customer
ORDER BY c_w_id, c_d_id, c_id
LIMIT 10 OFFSET 100;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> SELECT c_w_id, c_d_id, c_id, c_last
                                 -> FROM customer
                                 -> ORDER BY c_w_id, c_d_id, c_id
                                 -> LIMIT 10 OFFSET 100;
                                         info
---------------------------------------------------------------------------------------
  planning time: 586µs
  execution time: 1ms
  distribution: local
  plan type: custom
  rows decoded from KV: 110 (64 KiB, 1 gRPC calls)
  regions: local

  • limit
  │ offset: 100
  │
  └── • scan
        sql nodes: n3
        kv nodes: n2
        regions: local
        KV time: 1ms
        KV rows decoded: 110
        sql cpu time: 61µs
        actual row count: 10
        estimated row count: 110 (0.04% of the table; stats collected 14 minutes ago)
        table: customer@customer_pkey
        spans: LIMITED SCAN
        limit: 110
(22 rows)

Time: 3ms total (execution 3ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
SELECT c_w_id, c_d_id, c_id, c_last
FROM customer
ORDER BY c_w_id, c_d_id, c_id
LIMIT 10 OFFSET 100;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyMkN-OlDAUxu99iuZcaVIiDKPRXqE7TELCLCtwoTFkUtvD2CxQbEvGzYR3N4UdXY0m3kDPv-98v3MB-60DBunHu_xddkue77Kqrj7kL0iV5ulNTcTxfFSSEnGUj__123HryL4sDkRM1ukeDSnKXVqS95_-OkPy7JDVJApJsd9XqX-FQGHQEm95jxbYZ4ihoTAaLdBabXzqsjRk8juwkIIaxsn5dENBaIPALuCU6xAY1PxLhyVyiealF5bouOoW2avB5Po4jvf4ABRudDf1g2U_oa52z08ggUI1ct8VAIVicowkMU02NIlosgUKueqVW8Da1qJbwJqZgp7cL7vW8RMCi57wZTtg4Uz_H7FEO-rB4m90_9oU_rEpiOaGAsoTrne1ejIC74wWS-8aFovQkpBo3VqN1iAbriXrDPJ-td9QaDvt7wUMOG5ebVBug5ZHbbAVsQjeRts3wSYWMn4tQtlKCX6An6wHq77q8yJbP4zeVss7ixQO_B536ND0alDWKfFYmednPwIAAP__WebcqA==
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
SELECT c_w_id, c_d_id, c_id, c_last
FROM customer
ORDER BY c_w_id, c_d_id, c_id
LIMIT 10 OFFSET 100;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyMUt1u4jwQvf-eYjRX30pGJBQo9RUqpRJqWSpAlVYrhIw9oVadOLUdUVTxWPsC-2QrJ6Hq_kl7k3jOHB-fY88b-heDHFfT--lkDXJ72GrFQG5V-2--RvgAt8vFHGTlg83JwWJ5M13C9Zc_7oH72Xy2hjSBxe3tahpXCTIsrKLPIieP_Cte4IZh6awk762L0FtNmKlX5AlDXZRViPCGobSOkL9h0MEQclyLnaElCUWuG4UVBaFNLXs2OD4vtuUzHZHhxJoqLzx_D3W2e_gQEhmuShFZHWS4qAKH8QUb99g4ZeM-MrzXuQ51sCzzFNpgd48QrXsORa8pHe21jTrGSmEaLOicOKS5byn24EGRtIoUhzRthXbHQB4cCcVh2Ic7fd3g--XDBKQwxnNIG6gU2p2pzf7542QCPlAJ0lZFgP_pNXR1ET7VhG6ajt5JRM-_k3rd6D8Xr5BTbt0RhIkBQnQ4Sloz_sWALKs2z6j3_VtMtBNBPpEHW4Uy3lv0WEd8BxLcnBg2ZfuwPog9IU8_TMLsBnlyYv8-DEvypS08_TQHfzsp-eWkTnraMCS1p2YCva2cpAdnZc1tykUtVAOKfGi6aVPMinPLB0cib-xvGGbGxslCjuml6A92w7QzyIZZp98bDDpXV7thZ9gfyd3lkIRS8VkyI_Y-Bls92UMtuz6W0VYmjCeGc_FMNxTI5brQPmjZdk6n_34EAAD__xpbMc0=
```
</details>

---

### HAVING

#### EXPLAIN

```sql
EXPLAIN
SELECT s_w_id, count(*) AS low_stock
FROM stock
WHERE s_quantity < 15
GROUP BY s_w_id
HAVING count(*) > 100;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> SELECT s_w_id, count(*) AS low_stock
                                 -> FROM stock
                                 -> WHERE s_quantity < 15
                                 -> GROUP BY s_w_id
                                 -> HAVING count(*) > 100;
                                              info
-------------------------------------------------------------------------------------------------
  distribution: full

  • filter
  │ estimated row count: 3
  │ filter: count_rows > 100
  │
  └── • group (streaming)
      │ estimated row count: 10
      │ group by: s_w_id
      │ ordered: +s_w_id
      │
      └── • filter
          │ estimated row count: 54,455
          │ filter: s_quantity < 15
          │
          └── • scan
                estimated row count: 1,000,000 (100% of the table; stats collected 5 hours ago)
                table: stock@stock_pkey
                spans: FULL SCAN

  index recommendations: 1
  1. type: index creation
     SQL command: CREATE INDEX ON tpcc.public.stock (s_quantity);
(23 rows)

Time: 6ms total (execution 5ms / network 1ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT s_w_id, count(*) AS low_stock
FROM stock
WHERE s_quantity < 15
GROUP BY s_w_id
HAVING count(*) > 100;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> SELECT s_w_id, count(*) AS low_stock
                                 -> FROM stock
                                 -> WHERE s_quantity < 15
                                 -> GROUP BY s_w_id
                                 -> HAVING count(*) > 100;
                                              info
-------------------------------------------------------------------------------------------------
  planning time: 551µs
  execution time: 413ms
  distribution: full
  plan type: custom
  rows decoded from KV: 1,000,000 (325 MiB, 35 gRPC calls)
  DistSQL network usage: 1.8 KiB (57 messages)
  regions: local

  • filter
  │ sql nodes: n1, n2, n3
  │ regions: local
  │ execution time: 59µs
  │ sql cpu time: 59µs
  │ actual row count: 10
  │ estimated row count: 3
  │ filter: count_rows > 100
  │
  └── • group (streaming)
      │ sql nodes: n1, n2, n3
      │ regions: local
      │ execution time: 3ms
      │ sql cpu time: 3ms
      │ actual row count: 10
      │ estimated row count: 10
      │ group by: s_w_id
      │ ordered: +s_w_id
      │
      └── • filter
          │ sql nodes: n1, n2, n3
          │ regions: local
          │ execution time: 3ms
          │ sql cpu time: 3ms
          │ actual row count: 55,030
          │ estimated row count: 54,455
          │ filter: s_quantity < 15
          │
          └── • scan
                sql nodes: n1, n2, n3
                kv nodes: n1, n2, n3
                regions: local
                KV time: 791ms
                KV rows decoded: 1,000,000
                sql cpu time: 176ms
                actual row count: 1,000,000
                estimated row count: 1,000,000 (100% of the table; stats collected 5 hours ago)
                table: stock@stock_pkey
                spans: FULL SCAN
(47 rows)

Time: 416ms total (execution 415ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
SELECT s_w_id, count(*) AS low_stock
FROM stock
WHERE s_quantity < 15
GROUP BY s_w_id
HAVING count(*) > 100;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzMll9v2kgUxd_3U4zuE9k1wjP-B36CbWiLREwWyHar3cgy9oRYcTzUM1Y2ivjule0mwDgMmKZVX6LY4_zm3Jtz7swT8C8JuDD853I8GHmodT6azWd_jc_QbDgevpsj7j_4caShkOWpaP1-hgYzlLAHnwsW3qH308kFqn799HE4HSLuf8mDVMTiEf2X67oRImyhD9PJ1SX68_M3GPo4-Hvkfdggyy8pwroOGqQsol5wTzm4_wIGDQhoYMC1BquMhZRzlhVLT-WHo-h_cHUN4nSVi-L1tQYhyyi4TyBikVBwYR4sEjqlQUSzTsGLqAjipMSXyvvlT391Rx9Bg3csye9T7r4UvqkINJitgmKto3eIaRqk3dE7hm2bBgrSCGEHMXFLMw7Xaw1YLjaauAiWFFy8VcToHFy81o6v432cCJrRrGPuFlG9d1GfbFruuu7Im3dBg0kuXNTHeyURSZLZRNJguczoMhAs6zi7ovpFpydZRDMalftrMPA--95k7ntX43Grj8-KZk-uvLk_nXyatc4khZtNFo_oNuC3Nf71elOFIVXh7K1iw2WVOpn7RwVWlIr1U2qdXV34I2_e6hO51E0ZpuwP_SSDYEPtkDJqzxbZp8WStRg7WvDxoSNvFroya0XoLN1xelXoSNPQkSZ1vPTU-pGhs5pI2nJi95cKXXdvFW8ROvzTQodPMgg-MJZPC93uOCbHh05_m9C1n4-6KmzdpmHTm-h_6eWB-fV9YTOaSNpyoP1Lhc3eW8UbhK33s7LWO8kemPyIqJEjOpqnr_X01XZ6rM1WHWxJX74uxpbFWE0aM6V8xVJOj9pKl7Zq40I9jZa0KpWzPAvpZcbC8tvqcVKCyhcR5aJaxdXDKH1e4iKjwf3LxXabhJUksp9kyiQik_COJmMHhbdRTjOUglTdy45HdRUoQ0YZylaZiqbbMspU__8shayezLKULHu_LCKTbCXJ2U-yZJJzshe6zVAqL9S8rkapvFAze1fZqp7CCzWz9072Aqm5HR8YDIrJUGepRwNWzIZadPDpw6GWnQMsBaoWnQMolSNq4cHq8YBV86GWH_wdA6KWIKyeEFgxIvTiCLpJWHEPLe5DAdWjHrHa5CaM2mYY6u3FIjTbXewYdKHj0DZDKP4gWPLiHJzdsocSO39cFafYTZBwqsFFcEfPqaDZfZzGXMTht5X1-revAQAA__9hChM4
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
SELECT s_w_id, count(*) AS low_stock
FROM stock
WHERE s_quantity < 15
GROUP BY s_w_id
HAVING count(*) > 100;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzMWdtu27gWfT9fQfApOUeGedXtKWmatkEbu8ilRXEmMBSJcYTIkivSk2SKfNb8wHzZQJKvutCS4wB9KSqS2uZaXHuvTeUXlD8j6MLL0y-nJ1dAjh5HYWAAP5nF6uC_h-D4EkTJ40iqxH8AHy6G56D47_dPpxenQI5-zrxYheoZ_DFDiPoAc_DxYnj9Fbz7MQ8GPh1_Oxt8XIXMVwqAEYIGjJNADLyJkND9P8TQgAQakMIbA07TxBdSJmk29StfeBY8QRcZMIynM5UN3xjQT1IB3V9QhSoS0IVX3m0kLoQXiLSfxQuE8sIoD5_v_Cj_dzR9EM_QgCdJNJvE0l0CXyGCBrycetlcH_UJY5T0-qhPTZNR4MUBwBZI1L1IJTTg528g2590QYyLx1SMwyR7OUp8LyrGVDgRLqDMmczfSZNHCQLhJ4EIXMAQMhAnxdTtsxISpMILXIApAufhu2JifPH1BPheFEkXYFaMTb0wXSxeRTn_dnICpBLTgnpwIJ5UP4zV4XJRnxFsYI6Wi4V4qFnM-4xDA068JzARkyR9Bl6UwVLZrvFib_JnBPzpbI6SFyBvPeXfCwmSmZrOlAuok_GT414MLTZ882LAYmx-slJ5YwFdvCaFs_fQxS9GezV8CCMlUpH22aYUinEXHJGVcF3XPRtc2dCAw2xfR9lOxZPwZypM4jks27b--VtW0NqWUwy3wEuIgWgzXFKCy7rAPR6PUzH2VJL2rU3AOZphGog0O7T86XjwYzQYXo0G11--HBzhwywdhteDq9HF8PvlwWEteruA2SiFzzVSWL5VJqdCjVNiZQXs9hnce_K-gunmZcUcLTFnNTK3ipsUjJTj_q8IrKEXo134vbw-H50Nrg6OSB29ZBd2SVtyaaPkWDnD0E4phqk-x_KSv0qyMnpWl1js1eB4GRzdAIfbuwnZm5vkJpK5CUeW5RRuQmrdhGxzE2zZ9W6CTdsgxKy6Cef1ZmJWvWQVQ-Ml80V9bFkGwVzvJdjuY7url5B6L8EmL8tgseG2XkK6aGEpdL4fL6E2qpM8tXiD6Kt4bcNhVmsr4V3QrtU6-w2shNp4h2K3fGtrQbD3aiV2I3P7sBL8Blbi7GIlDU1MtYVpbyV4pwzDW9q1t7SSZnAVK9nszUh7K0H7sZLe4mZSWIhdayF0m4UQEzVcSCg2LFJ3IWFNFxJecyFZRtFdSIpFfca5gWy25UJi9ZnV1UQsWmsiLN_Z5oVkvuG2JoK6qGAp8S3NUlsTwZOq0nFbpIQZiOPW_kG7AF0rcOYb-EeBsVN5q6elkv8Y7dU6zEbS9mAdzv6dA9NdjBlTUl9eK5rjrb3D2SmvMHmVdXBc5x28oe3ogK5iHqSFMGZxnTRqVTFIesm0j0u9acUZea010np4bGturPCZZXy8y_FdCDlNYilKOOt_CpV-qoczQkQwFgV7MpmlvviaJn6-tngc5oHygUBIVczi4uEsXkxJlQpvsvzMtB4JayOR5kisHImUI-GNPdGNUDiHnTMAY6Eek_QBRJ4Ssf_sAhvNu5rFzKMXqvmhOkW9C4QUaehF4V_emg7M0nv5KafCF-GfufOvTS2MfzFHuAnerc1PhJTeeHMJaVNoGbxZp8nqRlMzS5WvVo7GK-iinmXTWVYoMZmCIJQPYJbBcgEC1XLXtlGmmxCLDyvtMdrtlWBaqFkJSKME6miVQHRKIGybEmjLjnuDJVpmiWpTj2mS2CyHYvp6wPeTe5RTDeWEaymnOsoZ2ka5uYswnTJPXMuT2Uw5KUcytZGs5ki8HMnaX910eOPZ2fNOpv7ssPmWZ5d_Cuh6eHY3njrQZBLSSBOjto4noi8rr-SpVVkpa7zi6Hqemotv2WBMXcO8m8GY7T9WbGCs9Bq2NvscTems-LGzv9KpSb8tpVOffq90q1als0Q5qXg63tJzaprOaix914k1bWfFRfHOfWfl6-L8i9E-FY9Nq6Xm-eYBVCx-C84u9c9srn_E1PXXv1_5qzj8Fpo69J4Wak5nPU0U_XbNZ6V_wfruE-vaz0oLg7v3n8tgFZ_H-iYNa7o0lN2Y76LkcRQG0IW-4zl3GLMeo8zpMRbYPY9yr4c5RZbtsDsn_6vdXeSNZXZtv7xPHvOwV8_T7NJ950VSGPDcexDvhRLpJIxDqUJ_PvPy8p9_AwAA__8cmtdB
```
</details>

---

### DISTINCT

#### EXPLAIN

```sql
EXPLAIN
SELECT DISTINCT ol_i_id
FROM order_line
WHERE ol_w_id = 0;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> SELECT DISTINCT ol_i_id
                                 -> FROM order_line
                                 -> WHERE ol_w_id = 0;
                                          info
-----------------------------------------------------------------------------------------
  distribution: full

  • distinct
  │ estimated row count: 95,896
  │ distinct on: ol_i_id
  │
  └── • scan
        estimated row count: 306,113 (10% of the table; stats collected 19 minutes ago)
        table: order_line@order_line_pkey
        spans: [/0 - /0]
(10 rows)

Time: 2ms total (execution 2ms / network 1ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT DISTINCT ol_i_id
FROM order_line
WHERE ol_w_id = 0;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> SELECT DISTINCT ol_i_id
                                 -> FROM order_line
                                 -> WHERE ol_w_id = 0;
                                          info
-----------------------------------------------------------------------------------------
  planning time: 474µs
  execution time: 125ms
  distribution: full
  plan type: custom
  rows decoded from KV: 306,511 (24 MiB, 4 gRPC calls)
  DistSQL network usage: 1.6 MiB (1,151 messages)
  regions: local

  • distinct
  │ sql nodes: n1, n2, n3
  │ regions: local
  │ execution time: 50ms
  │ sql cpu time: 50ms
  │ actual row count: 95,395
  │ estimated row count: 95,896
  │ distinct on: ol_i_id
  │
  └── • scan
        sql nodes: n1, n2, n3
        kv nodes: n1, n2, n3
        regions: local
        KV time: 172ms
        KV rows decoded: 306,511
        sql cpu time: 39ms
        actual row count: 306,511
        estimated row count: 306,113 (10% of the table; stats collected 19 minutes ago)
        table: order_line@order_line_pkey
        spans: [/0 - /0]
(28 rows)

Time: 127ms total (execution 126ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
SELECT DISTINCT ol_i_id
FROM order_line
WHERE ol_w_id = 0;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJy0lVFvmzAUhd_3K9B92iQjMBgISJM6NZkWqU27JNImTVHkYqdBJZhhoq6q8t8nkzUkpLBA07eY63w-9xzr-hnk7xgCGPy8vfoyHGkf-8PJdPL96pM2GVwNLqeaWg9Hl1NNxPNoHjHt6_jmWhMZ49k8jhKu_fg2GA9U9VFVP2smIEgE4yO64hKCX4ABgQUIbJghSDMRcilFpkrPxcYh-wOBiSBK0nWuPs8QhCLjEDxDHuUxhwCm9C7mY04Zzwx1AOM5jeICX0q5KH_O0wf-BAguRbxeJTJ40Yde2gAEk5SqiqFj3dCxQQwdO4QYRKMJ07Am8iXPAMHNOg-0CwtmGwRinZcaZU7vOQR4r6lhHwJzg07vqx_JPErC3LAPm7rAlfPKv9w9aUsql6_sLzVZFU12raaSu04K-zg7IBfUWtXuf1SXiuyKIvdAET49fXz29Mvki3vgGrplE9PwOmSP23S1c5G8a_akVtPbsvc6Z-8dKLJOz946f_a7tIvsfUO3sOkY2OoQvtWmrZ2NzruG79Rqelv4vc7h986raCR0kRp-ZePrUkhFit8msDGXqUgkP-kks3KSjpV2zu75tlEp1lnIbzMRFnu3y5sCVHxgXObbKt4uhslLSeYZp6vdQ7NPwlUS3idZByS8T7LbkZx6ktuO1Ksn-VWS1eiTX0_CVhVlN6JIveW4SiJdLSftSA2We-1IDZbjoxvldPb86Eq5jSiv3vOj9LyunjvtSA2e99qRmjw_ulK9zp4f3Sm_ebSYTbNlhmARC_VyQgAkpB61HaJj17R1wgjTqcdCfeFaPmbMtwlTI3gR03uphuZkKR4L7PQpVSNvQWPJEVzTB97nOc9WUaJekvBfZbP58DcAAP__B9kVcg==
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
SELECT DISTINCT ol_i_id
FROM order_line
WHERE ol_w_id = 0;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJy8md1O5DoSx-_3KSxf7UpuEn8nkVYaLbBaNMvMCNDsxQqhkBiISCc9sfsAZ8RjnRc4T3aUD7o7iZNOoDV307ZTrvq5_C_X8BPqHykM4OXpf0-Pr8DJ2eXV2ZfjK5CnN8lNEoN_X3w9B3kRq-ImTTIF_vef04vTcvapnP0ncCGCWR6rL-FSaRj8H2KIIIEIUniN4KrII6V1XpRTP6uFZ_EzDFwEk2y1NuXwNYJRXigY_IQmMamCAbwKb1N1ocJYFU65QaxMmKSV-a0rn7b_vFk9qheI4HGerpeZDt78Q29hQAQvV2E54yzwwllghzkLzBlzGAizGGCQmwdVQAS_rk0APpUBfP4OSn91ADJc_yzUfZKXRtI8CtN6zCRLFQDOlrpZkz9pEKsoj1UcAMw9RDivp25fjNKgUGE5QcB58q96_P7i2zGIwjTVAWg2XoVJsVm6sXH-_fgYaKNWIMrXmQF_V8_GSTLzj80iBwuMfCY3i5V67C9mDoMILsNnsFTLvHgBYVpGZCqP3cYx_SMF0WrdBEhoFeBtaKIHpUG-NqsSFK78qmLeDtXuXr8iWI81h6xNeK9ggHey4uwEBu4rmp4YJ4k2SRYZh7az4lN5QupZRWuT5FnjM_YqnwfiPOLWQJuPJgQqfUSo7MS5dfX2BTyE-qHn5_XrlgXpsKCDLLZ211mV9ypuWa6sDtISE2jJEVgcu-CzBZa0siK-7LKiGEkpBnOCdjiIFgc8XSzwwcViKxSVbAhnQShzHTkkFWSfVBDXLhWcIuFalIIdYbtU4L5UbGyMKEW9xuEMUUHHdQJXPO0pwY6I9f7Yrw-n3YxoXJ2qEnhORmzynk3IezGS99K3572YGCTDiHneQSWCDYL4mETIXysRnrBIhODTJUK2OJDpEkEOLxEbUagkwncWBLvcwWRII-g-jaDCrhE-Q4LjvkbIIzpZIzY2RjSiXuP4EglB3q8RW7c6NZZZk8Lv3Z_G16kiQebkxCbz-ZSnBB5JfX9AJZqP9ocpMHIZO6hM8EEUH5MJ79fKhOi9uihGvqCTZcI7LIcv-SJfOX4bQjd-6oo__9D9J7TfDHej9JjXS3yOqD9cHVknSn9O4l8ovcozrTrR2ndyOzstcIlFxfeqZqjzdRGpb0UeVWvrn18rQ9VArLSpZ3H94yx7m9KmUOFy0wLsWsJdS3jXEmlZwpWvxnoS0h3rAFyvScVyvjwro5YrECf6Eax1eK8C4AJL7Xe5_RgtLQIRiGEXXu8GS-cFyweDzZR5yotHkIZGZdFL6RmtPXubeQoT8-Z1_S6LlVZFEqbJ7-EOJp_g9odVEIWKVPJbSYoIRCjemX-rPZsFRDQo31YslS4R7i7C3LVR6yd_s12LmphHzZtBzeOD1CQdoSaYt48a98UoNTmBGsM2atS3UCu3a1Hzu9TI6BX1D0RNjFCra-IAsqZNHEG2KbUjyChh87rSXWSYdJnRUWZsWNZw1xJ7p6xZbjoZpE_G6FMxftMxRbLiNHQAGPP9B8CFrTsivf8pqjdr4WfzmA2rY7cUkLE-752lADNsLwWsdzvLWCVrxyrnxTpL09zh_PBH8oN4dF9--PjD-cFs-cGYhVm5Wft69t4K_HCSNgxNyg9ImuCjkuZ5-4nV4jWji24x6z05xCgzOSxpPXGUh5I07nmD9NmYpHGypwy7iFYt12DKSrL_AHxbyvpurwjXm7Xw83nM5jz42HARZnyMGWP7mJHRpMUST2Bme7l4_YdLvVmLmTeP2bA0dssAG_2bwPvKAJVyoLHrlbwqP3jnevbeCd5cSduY6pVPf7wnc8easmsE79L86SaJYQCxR9Wdf3e7uMOeWDAhw0VI_HBxK3DEuLyNuVe2P3dpeK_LbvPyIX-qzF69rMpe8S5MtULwPHxUJ8qoYplkiTZJ1My8vv7trwAAAP__BflB2g==
```
</details>

---

### Correlated Subquery

#### EXPLAIN

```sql
EXPLAIN
SELECT s.s_i_id,
       s.s_quantity,
       (SELECT sum(ol.ol_quantity)
        FROM order_line AS ol
        WHERE ol.ol_w_id = s.s_w_id
          AND ol.ol_d_id = 1
          AND ol.ol_i_id = s.s_i_id) AS total_qty_d1,
       (SELECT max(ol.ol_o_id)
        FROM order_line AS ol
        WHERE ol.ol_w_id = s.s_w_id
          AND ol.ol_d_id = 1
          AND ol.ol_i_id = s.s_i_id) AS last_order_d1
FROM stock AS s
WHERE s.s_w_id = 0
  AND s.s_quantity < 15
  AND EXISTS (
    SELECT 1
    FROM order_line AS ol
    WHERE ol.ol_w_id = s.s_w_id
      AND ol.ol_d_id = 1
      AND ol.ol_o_id BETWEEN 2981 AND 3000
      AND ol.ol_i_id = s.s_i_id
  )
  AND NOT EXISTS (
    SELECT 1
    FROM order_line AS ol
    WHERE ol.ol_w_id = s.s_w_id
      AND ol.ol_d_id = 2
      AND ol.ol_o_id BETWEEN 2981 AND 3000
      AND ol.ol_i_id = s.s_i_id
  );
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> SELECT s.s_i_id,
                                 ->        s.s_quantity,
                                 ->        (SELECT sum(ol.ol_quantity)
                                 ->         FROM order_line AS ol
                                 ->         WHERE ol.ol_w_id = s.s_w_id
                                 ->           AND ol.ol_d_id = 1
                                 ->           AND ol.ol_i_id = s.s_i_id) AS total_qty_d1,
                                 ->        (SELECT max(ol.ol_o_id)
                                 ->         FROM order_line AS ol
                                 ->         WHERE ol.ol_w_id = s.s_w_id
                                 ->           AND ol.ol_d_id = 1
                                 ->           AND ol.ol_i_id = s.s_i_id) AS last_order_d1
                                 -> FROM stock AS s
                                 -> WHERE s.s_w_id = 0
                                 ->   AND s.s_quantity < 15
                                 ->   AND EXISTS (
                                 ->     SELECT 1
                                 ->     FROM order_line AS ol
                                 ->     WHERE ol.ol_w_id = s.s_w_id
                                 ->       AND ol.ol_d_id = 1
                                 ->       AND ol.ol_o_id BETWEEN 2981 AND 3000
                                 ->       AND ol.ol_i_id = s.s_i_id
                                 ->   )
                                 ->   AND NOT EXISTS (
                                 ->     SELECT 1
                                 ->     FROM order_line AS ol
                                 ->     WHERE ol.ol_w_id = s.s_w_id
                                 ->       AND ol.ol_d_id = 2
                                 ->       AND ol.ol_o_id BETWEEN 2981 AND 3000
                                 ->       AND ol.ol_i_id = s.s_i_id
                                 ->   );
                                                         info
----------------------------------------------------------------------------------------------------------------------
  distribution: full

  • render
  │
  └── • group (hash)
      │ estimated row count: 172
      │ group by: s_i_id
      │
      └── • lookup join (left outer)
          │ estimated row count: 172
          │ table: order_line@order_line_pkey
          │ equality: (s_w_id, lookup_join_const_col_@70) = (ol_w_id, ol_d_id)
          │ pred: ol_i_id = s_i_id
          │
          └── • render
              │
              └── • group (hash)
                  │ estimated row count: 172
                  │ group by: s_i_id
                  │
                  └── • hash join (right outer)
                      │ estimated row count: 176
                      │ equality: (ol_w_id, ol_i_id) = (s_w_id, s_i_id)
                      │ right cols are key
                      │
                      ├── • filter
                      │   │ estimated row count: 295,919
                      │   │ filter: ol_d_id = 1
                      │   │
                      │   └── • scan
                      │         estimated row count: 2,998,165 (100% of the table; stats collected 41 minutes ago)
                      │         table: order_line@order_line_pkey
                      │         spans: FULL SCAN
                      │
                      └── • hash join (anti)
                          │ estimated row count: 176
                          │ equality: (s_i_id) = (ol_i_id)
                          │ left cols are key
                          │
                          ├── • hash join (semi)
                          │   │ estimated row count: 177
                          │   │ equality: (s_i_id) = (ol_i_id)
                          │   │ left cols are key
                          │   │
                          │   ├── • filter
                          │   │   │ estimated row count: 5,789
                          │   │   │ filter: s_quantity < 15
                          │   │   │
                          │   │   └── • scan
                          │   │         estimated row count: 106,300 (11% of the table; stats collected 5 hours ago)
                          │   │         table: stock@stock_pkey
                          │   │         spans: [/0 - /0]
                          │   │
                          │   └── • scan
                          │         estimated row count: 172 (<0.01% of the table; stats collected 41 minutes ago)
                          │         table: order_line@order_line_pkey
                          │         spans: [/0/1/3000 - /0/1/2981]
                          │
                          └── • scan
                                estimated row count: 167 (<0.01% of the table; stats collected 41 minutes ago)
                                table: order_line@order_line_pkey
                                spans: [/0/2/3000 - /0/2/2981]

  index recommendations: 3
  1. type: index creation
     SQL command: CREATE INDEX ON tpcc.public.order_line (ol_w_id, ol_i_id);
  2. type: index creation
     SQL command: CREATE INDEX ON tpcc.public.order_line (ol_w_id, ol_d_id, ol_i_id) STORING (ol_quantity);
  3. type: index creation
     SQL command: CREATE INDEX ON tpcc.public.stock (s_w_id, s_quantity);
(70 rows)

Time: 11ms total (execution 10ms / network 1ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT s.s_i_id,
       s.s_quantity,
       (SELECT sum(ol.ol_quantity)
        FROM order_line AS ol
        WHERE ol.ol_w_id = s.s_w_id
          AND ol.ol_d_id = 1
          AND ol.ol_i_id = s.s_i_id) AS total_qty_d1,
       (SELECT max(ol.ol_o_id)
        FROM order_line AS ol
        WHERE ol.ol_w_id = s.s_w_id
          AND ol.ol_d_id = 1
          AND ol.ol_i_id = s.s_i_id) AS last_order_d1
FROM stock AS s
WHERE s.s_w_id = 0
  AND s.s_quantity < 15
  AND EXISTS (
    SELECT 1
    FROM order_line AS ol
    WHERE ol.ol_w_id = s.s_w_id
      AND ol.ol_d_id = 1
      AND ol.ol_o_id BETWEEN 2981 AND 3000
      AND ol.ol_i_id = s.s_i_id
  )
  AND NOT EXISTS (
    SELECT 1
    FROM order_line AS ol
    WHERE ol.ol_w_id = s.s_w_id
      AND ol.ol_d_id = 2
      AND ol.ol_o_id BETWEEN 2981 AND 3000
      AND ol.ol_i_id = s.s_i_id
  );
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> SELECT s.s_i_id,
                                 ->        s.s_quantity,
                                 ->        (SELECT sum(ol.ol_quantity)
                                 ->         FROM order_line AS ol
                                 ->         WHERE ol.ol_w_id = s.s_w_id
                                 ->           AND ol.ol_d_id = 1
                                 ->           AND ol.ol_i_id = s.s_i_id) AS total_qty_d1,
                                 ->        (SELECT max(ol.ol_o_id)
                                 ->         FROM order_line AS ol
                                 ->         WHERE ol.ol_w_id = s.s_w_id
                                 ->           AND ol.ol_d_id = 1
                                 ->           AND ol.ol_i_id = s.s_i_id) AS last_order_d1
                                 -> FROM stock AS s
                                 -> WHERE s.s_w_id = 0
                                 ->   AND s.s_quantity < 15
                                 ->   AND EXISTS (
                                 ->     SELECT 1
                                 ->     FROM order_line AS ol
                                 ->     WHERE ol.ol_w_id = s.s_w_id
                                 ->       AND ol.ol_d_id = 1
                                 ->       AND ol.ol_o_id BETWEEN 2981 AND 3000
                                 ->       AND ol.ol_i_id = s.s_i_id
                                 ->   )
                                 ->   AND NOT EXISTS (
                                 ->     SELECT 1
                                 ->     FROM order_line AS ol
                                 ->     WHERE ol.ol_w_id = s.s_w_id
                                 ->       AND ol.ol_d_id = 2
                                 ->       AND ol.ol_o_id BETWEEN 2981 AND 3000
                                 ->       AND ol.ol_i_id = s.s_i_id
                                 ->   );
                                 ->
                                                         info
----------------------------------------------------------------------------------------------------------------------
  planning time: 3ms
  execution time: 528ms
  distribution: full
  plan type: custom
  rows decoded from KV: 3,234,032 (268 MiB, 45 gRPC calls)
  DistSQL network usage: 6.6 MiB (1,494 messages)
  regions: local

  • render
  │
  └── • group (hash)
      │ sql nodes: n1, n2, n3
      │ regions: local
      │ execution time: 848µs
      │ sql cpu time: 845µs
      │ actual row count: 6
      │ estimated row count: 172
      │ group by: s_i_id
      │
      └── • lookup join (left outer) (streamer)
          │ sql nodes: n1, n2, n3
          │ kv nodes: n1
          │ regions: local
          │ KV time: 32ms
          │ KV rows decoded: 60,914
          │ execution time: 55ms
          │ sql cpu time: 39ms
          │ actual row count: 6
          │ estimated row count: 172
          │ table: order_line@order_line_pkey
          │ equality: (s_w_id, lookup_join_const_col_@70) = (ol_w_id, ol_d_id)
          │ pred: ol_i_id = s_i_id
          │
          └── • render
              │ execution time: 436µs
              │ sql cpu time: 436µs
              │ actual row count: 6
              │
              └── • group (hash)
                  │ sql nodes: n1, n2, n3
                  │ regions: local
                  │ execution time: 886µs
                  │ sql cpu time: 882µs
                  │ actual row count: 6
                  │ estimated row count: 172
                  │ group by: s_i_id
                  │
                  └── • hash join (right outer)
                      │ sql nodes: n1, n2, n3
                      │ regions: local
                      │ execution time: 7ms
                      │ sql cpu time: 7ms
                      │ actual row count: 6
                      │ estimated row count: 176
                      │ equality: (ol_w_id, ol_i_id) = (s_w_id, s_i_id)
                      │ right cols are key
                      │
                      ├── • filter
                      │   │ sql nodes: n1, n2, n3
                      │   │ regions: local
                      │   │ execution time: 4ms
                      │   │ sql cpu time: 4ms
                      │   │ actual row count: 307,787
                      │   │ estimated row count: 295,919
                      │   │ filter: ol_d_id = 1
                      │   │
                      │   └── • scan
                      │         sql nodes: n1, n2, n3
                      │         kv nodes: n1, n2, n3
                      │         regions: local
                      │         KV time: 1s
                      │         KV rows decoded: 3,072,732
                      │         sql cpu time: 492ms
                      │         actual row count: 3,072,732
                      │         estimated row count: 2,998,165 (100% of the table; stats collected 41 minutes ago)
                      │         table: order_line@order_line_pkey
                      │         spans: FULL SCAN
                      │
                      └── • hash join (anti)
                          │ sql nodes: n1, n2, n3
                          │ regions: local
                          │ execution time: 179µs
                          │ sql cpu time: 305µs
                          │ actual row count: 6
                          │ estimated row count: 176
                          │ equality: (s_i_id) = (ol_i_id)
                          │ left cols are key
                          │
                          ├── • hash join (semi)
                          │   │ sql nodes: n1, n2, n3
                          │   │ regions: local
                          │   │ execution time: 882µs
                          │   │ sql cpu time: 991µs
                          │   │ actual row count: 6
                          │   │ estimated row count: 177
                          │   │ equality: (s_i_id) = (ol_i_id)
                          │   │ left cols are key
                          │   │
                          │   ├── • filter
                          │   │   │ sql nodes: n1, n2, n3
                          │   │   │ regions: local
                          │   │   │ execution time: 225µs
                          │   │   │ sql cpu time: 222µs
                          │   │   │ actual row count: 5,472
                          │   │   │ estimated row count: 5,789
                          │   │   │ filter: s_quantity < 15
                          │   │   │
                          │   │   └── • scan
                          │   │         sql nodes: n1, n2, n3
                          │   │         kv nodes: n1, n2, n3
                          │   │         regions: local
                          │   │         KV time: 70ms
                          │   │         KV rows decoded: 100,000
                          │   │         sql cpu time: 19ms
                          │   │         actual row count: 100,000
                          │   │         estimated row count: 106,300 (11% of the table; stats collected 5 hours ago)
                          │   │         table: stock@stock_pkey
                          │   │         spans: [/0 - /0]
                          │   │
                          │   └── • scan
                          │         sql nodes: n1
                          │         kv nodes: n1
                          │         regions: local
                          │         KV time: 356µs
                          │         KV rows decoded: 195
                          │         sql cpu time: 49µs
                          │         actual row count: 195
                          │         estimated row count: 172 (<0.01% of the table; stats collected 41 minutes ago)
                          │         table: order_line@order_line_pkey
                          │         spans: [/0/1/3000 - /0/1/2981]
                          │
                          └── • scan
                                sql nodes: n1
                                kv nodes: n1
                                regions: local
                                KV time: 291µs
                                KV rows decoded: 191
                                sql cpu time: 55µs
                                actual row count: 191
                                estimated row count: 167 (<0.01% of the table; stats collected 41 minutes ago)
                                table: order_line@order_line_pkey
                                spans: [/0/2/3000 - /0/2/2981]
(142 rows)

Time: 534ms total (execution 532ms / network 2ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
SELECT s.s_i_id,
       s.s_quantity,
       (SELECT sum(ol.ol_quantity)
        FROM order_line AS ol
        WHERE ol.ol_w_id = s.s_w_id
          AND ol.ol_d_id = 1
          AND ol.ol_i_id = s.s_i_id) AS total_qty_d1,
       (SELECT max(ol.ol_o_id)
        FROM order_line AS ol
        WHERE ol.ol_w_id = s.s_w_id
          AND ol.ol_d_id = 1
          AND ol.ol_i_id = s.s_i_id) AS last_order_d1
FROM stock AS s
WHERE s.s_w_id = 0
  AND s.s_quantity < 15
  AND EXISTS (
    SELECT 1
    FROM order_line AS ol
    WHERE ol.ol_w_id = s.s_w_id
      AND ol.ol_d_id = 1
      AND ol.ol_o_id BETWEEN 2981 AND 3000
      AND ol.ol_i_id = s.s_i_id
  )
  AND NOT EXISTS (
    SELECT 1
    FROM order_line AS ol
    WHERE ol.ol_w_id = s.s_w_id
      AND ol.ol_d_id = 2
      AND ol.ol_o_id BETWEEN 2981 AND 3000
      AND ol.ol_i_id = s.s_i_id
  );
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzUWu9v2zgS_X5_BcFPCSCvRFI_LAMFnNu6Vy8SZy92sT3cBYbWYhJdHcuVZHSDIv_7QpJ_SBprJDqNnX5ZKKb9xJl5fPOG2-80_jqnPTr4_PvlxXBEzt4Px5Pxvy_PyXhwOfh1QuJf4mkwDXwte_q68hZJkDxp5Gyzvno8C-e_hPPt2jn5cHN9RcLIl9F0HiwkuRiTcE7--Di4GZCz9be_TQOfvMtA08dzcjF6T9Zrfr7GzkufBrtfpI_p4pgkYeLNp1-Tp6nPdpt69P5a_yjMsI-4obkXJ9P8VT7LXxwn4exLuhZvX3m2eQ15R4w1aDG_5H8rwxAzwqz1Kwef07psA2QNIR0cU5ov8s_B5I_BYES422XZojAMoyH29eroevJ6e-U_aq9Uo4vQlyPvUca091_KqEY51aigtxpdRuFMxnEYpUvfsy8O_b9oz9BosFiukvTjW43OwkjS3neaBMlc0h6deH_O5Y30fBnpBtWoLxMvmGfwu9D7u8fp8ot8ohr9NZyvHhdxj6zj1Mg6GdlDsHnYMINqdLz00u939A7TTb3DLNPUTeItfMIYCZMHGcX09lmj4SrZbTdOvHtJe6wQ3_A97RnPWvsQPwTzREYy0kU5vvzzHumzlFC9Xm84mnQrW9ih_PlEHrz4oQzR51pf0Nvn3U55ZadCZafFYjjlN2WnsZ_9F5RgK3XrAsR70q4bOjdNwTu6oQvbNkWWed6UeFEJxzko8cyoybzYKcZh-Wel5JuV3TIlnhSzz_iBZyHcMH__oSgUpMN0pneEYbDO-jkVA8X4zVL8VjV-Xhv_Dni1yCKSfgn6Nv1l01f2JPGjFz_8FgaLNIdmebOTp6XskcvBhwkZD66G5Lfr4YhqdC7vkrM-O38XBfcPyVnfTHXuepWkB1PbHLDDOWFXc2IezAn7GJzgBU7wH8AJpxq_fVJOdGs5cTGavB4nuFahRbealu4p08KNfWm5Gf7r44Rcf5oMbsqJSROwzU0a2i49lta3tb6jZSzYr-luJXSupJIX9_eRvPeSMNK5ACdPoxej_0xH15Pp6NPl5Vm-s_Gnq3UJy4scfiTOX3TYmVGNrb7_HlSzYvS2QvT7Q61-lOXoRi78tDluHImWcp70hUb6pkb6vN4kVV0Srz_qe0JLqbhWOu7WntISG1EFvAzDL6sl-X8YLEi4SJu9lqXoekT6LnmXRqIqkznFudY3tYzo9amo2jDuHshxwdtV-eri87E4XvVk4iVdviF6SyF6BY5vpVxktUQ4XbV0wioFyxTa9zGmm9Jwk_VwW-9wYRq6kxluW3XSYSrhbg23eYJJxzy0MN0fPulkA0466ViG47j5jJknvvWg0z0o74ydaNCpp8kxTJ31Jo1-vVIcIyf1LfTERtc9ZVo4O6XRVRLTotUz377RrZffFxtd580bXUelsAWjK_bOXT-z0RXGgRwXLYe5Uxpd8WocFy2HuSMa3fLwxtv7qUOvLpWN7tbaZkbX1TucGZbOeG64hKrV5SoBby2XdQKrax1aGvtHW93O5l6_tbFVotU2y-5pfK1bu9ljWDjxJm2tOGlOnLdqa51TpoXzU9paJeEsGruWtzuntLX1UvtiW9t987a2q1LYoq3dO2X91LaWHchx0XJ0O6WtNV-N46Ll6HZEW_sSnd4T7CjshEtddKuKvn831f9BLpRO2I2Ml-Eilq3eVVWyDku3L_17mccah6toJn-Pwln23fzP6wwo-8CXcZKvsvyP4WKzFCeR9B63_w6miMSqSKyI1C0hsSKSUITiBoJlq2EJXo9l8ioWR5Ml6pNlVpEEviskQkcNyqpHym9u20MxpIb5jWcRy1SJkBexXDUoqx4pN6ztoSoRlrFA4i08QoZkC4SIYzn1UByEiEMxF8ECIdoqIZbSxQG5cCwHgQLcwqEqIZaxQOYdBdkqQQlwqHEojlDeBBKIY1Vkq4wFJLCLypaLyFa3CuXimUd0ywKEwLE4oswWSD2OJUwEC5CeNfREpCnasJWB_lMG4wgYONoMNKBy-kV9mDZsjDgYRzqHDU5RA5hAFMwBbZaBPlTus0gfcoBWMCD55QJY9QUAjGW4tmIeRxULNTmQsg29CHM5kGVAXssZc-ozBrPfoGNIlEB7GrAwpwMphmOhVgeeJCCwrZ0Ah4KBg2FWAKhiAxbqBWD6cY3FOiWkRYP2Y60SnqQG8cd6JThJHBd_joi_CVSR48MH2i7h8NEwFWH9EhSgAQxtmIAZHJ-LODIY2aCaHBd_biJg4ADwBr-PNUxIDRwMa5gOOOYNYGjDBIrNgfy3b5hAzTgu_xyRf8hZFXdd7nGqWGjDhJRV8tflhglZhhtsjjhsWMoGMUOihJXEsbCGCfna4PyxhglvP4DIth-dQSkbwLCGCTjWgIU2TJB-oXIjVm6YgBYNWFjDFKAtNYChDRN0EtFwKYaIvwVYJhpuoLCGCXOGg6ENExaz4cYOa5iwAPhMIpCZxIacbRB_GwGD1Wy4WsEaJjyZOBjaMOHdZMNdFNYwoQAB-W_fMOEFLC7_ApF_4_lWo3fz8Ns08GmPepLPPDG763iWY3VM1zE6rsHuOh63XMfu3snunUnTH3j3Me19p-OH8FsGO3laypj27rx5LDV65X2R72Uio8dgEcRJMFuvPD__4-8AAAD__-9E-2Q=
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
SELECT s.s_i_id,
       s.s_quantity,
       (SELECT sum(ol.ol_quantity)
        FROM order_line AS ol
        WHERE ol.ol_w_id = s.s_w_id
          AND ol.ol_d_id = 1
          AND ol.ol_i_id = s.s_i_id) AS total_qty_d1,
       (SELECT max(ol.ol_o_id)
        FROM order_line AS ol
        WHERE ol.ol_w_id = s.s_w_id
          AND ol.ol_d_id = 1
          AND ol.ol_i_id = s.s_i_id) AS last_order_d1
FROM stock AS s
WHERE s.s_w_id = 0
  AND s.s_quantity < 15
  AND EXISTS (
    SELECT 1
    FROM order_line AS ol
    WHERE ol.ol_w_id = s.s_w_id
      AND ol.ol_d_id = 1
      AND ol.ol_o_id BETWEEN 2981 AND 3000
      AND ol.ol_i_id = s.s_i_id
  )
  AND NOT EXISTS (
    SELECT 1
    FROM order_line AS ol
    WHERE ol.ol_w_id = s.s_w_id
      AND ol.ol_d_id = 2
      AND ol.ol_o_id BETWEEN 2981 AND 3000
      AND ol.ol_i_id = s.s_i_id
  );
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJzkXetu21iS_r9PQfBXAlDhufKQAhpQJu3ezkziDGz3zCx2A4OWGEcbSXSL9CbeRh5rX2CfbMGbLLLOKfJQ8iU7fwJZpEhWnfrq8lUd5g83-33lTt3zk3cnby6c7FV2ubxcLrzy0--38SZf5nee86I5frt-ka5epavdsZfOL2cf3jvpdpFsL1fLTeK8PnfSlfP3X0_OTpwX9dlfL5cL56fyosXHl87r05-d-tiiOkZftr5d3v-i-FgcPHfyNI9Xl7_nd5cLev9Q6_hb_aO0vPYjPtAqzvLL6lYLWt04y9P5l-JYtrvli-Y2zk8OqS-6r1_nP24J4XOHyvqWJ_94e35xvhOQ9og0WqZCX86fTi7-fnJy6rAopOVBTgjpkb0-evrh4uGelR3rWV3P3aSL5DReJ5k7_XeXup7LXM_l7kfPvdmm8yTL0m1x6I_yxLeLb-6UeO5yc3ObF19_9Nx5uk3c6R9uvsxXiTt1L-KrVXKWxItk6xPXcxdJHi9X5eXvRZ_df7y8-ZLcuZ77Jl3drjfZ1Knl9JxaGeWHZfOhsQzXc89v4uL8iT-hvvAnVArhCyfeLBxKnTT_nGwz13P_8jenePRs6mxo9ec2uV6mxS9X6TxeVd_ly3UydbgS6_o32_Rr5iySebpIFlOHepQpL6T1Fa7u8iRztkm8mDqhcN4v_1R9f3321zfOPF6tsqkTVV_dxMttc-r-Vd7_7c0bJ8uTG2ee3m5y50XyLfeXm_zl3mk-9aiUHud894Mk-QJ_wJTPlOu56_ibs07W6fbOiVeFcHn57KR-wOz3lTO_ua1lpREtZb2K8_nnJHPS2_zmNi_vTgobKBWw92X95B-_e271bb3-WR5fJ-6U7hnM25_dKfnuDbeZX5arPNkmW5-3Dab6furMaIHQ6XT69vQidD03-ZbMb_NlumlkKSXpyKeVTtGuaEHohVJ05Lp_tKs753OcfW4_14x5M-5-_H4vPuuIz23E34eMat-p9Jmz8l8AlF1AqmGSacDhE58JwdnEJz4PAsFLfLBx8GCRHh0i8phUEBo00EODQWjsLoHgojrHl9SLGMURIX1pjQe9wYioazD1o5qAwDuWoEYBgRIDEvh9SDTjQRD5v_8DISGIqL7uF5J5itiCgrYQITp6oFYeYR8SlI0MI2kTNPTxZA8lE-pTf8IJoZP6cxFHLeEheFipF4aPSGrQIZ2_6NBBNYGj_D0WMiLp75-kBQX1qREUnNQP07aYgOoNBgaISFpai2hZi-xaCzNay_2Fbzfl-ieL1qU_Fr_sO0Vjcr_G2ec_p8tNYXGi_bAXdzfJ1Hl38suFc37y_q3z5w9vT13PXSWf8hcz-vKn7fL6c_5iJoqE6kOhjhn1qhgBscmZqnRqtRC7X3VXgnRXghyE2qC7DmI0aoPHQC3bQy0bhVoWUiNqNekeFRao7Uv0Iurvn3Qs1Ao5GLXdhM4OtaprLcGTojY0ovb16cWBqA3HgDZ8IMwyrwPbsLsQ4VMuBCO6hTh7-6-_Xjgffrs4OWsvRaHy3WoUot0viPRmgTdT3kxo1oStzSsi9CvC9CUPwIUxu4s6imZWWc3r6-ttch3n6dZnHPhhz319-m-Xpx8uLk9_e_fuRaWH89_e1ybaPsjgV_ylznCjALPcnZ6Kw4Wu8mR94yyW2RfnNouvk6lDHI1hR0xv2b2atItGlHTVba6rRhnt_oIEFgti0n77K6FbEMYltiBq1ILsLtq7IN2kfk_Z3RKemb25RpWn6SS98VnU1uJZslkUdUtTvHuFk3Vm3HNmwnNmTFe8UKotXqghF7URsVums8hGxMK91dkNZ8ZY0_JwaNbzLk2_3N44_5kuN066KYo7r7S6D6fOLHJ-qtRjlxpVbpN5M-GVztOtJSpTm0I1zd9ZHq9WtWql5GtbLsBABXDiCR0VwF5xPRegYN60uwaSOlXn-Jx6NArwBEqVnMptliycLN8m8TrZamGJRBP-Smo5A6bnDLiFRXbpAm4ufHD_xeUw__X-9T8OCihMRscPKEwayptecFsGlC4rweWDBRQeWiyIRUDZpaq8RLnOhXKCBv1xMYazIzjgbp3P24kqtagvH6O30GotlEVm4E8YF8RXJZEaaIlU1ltzEmlgUoPQC4MA-k8u9e5TaKjU3TUwLrU6yRcq8gIZ9ZSg1KfmItTAp0b6XFvIEJhL_cBDWwvUxmR2jKoY11oIFNNlI0HjBYHvF13xOPMUtWXHehsMYixuwqM3GMq-wsQnviRKRVUDrsKFLSwCPSpY4HHKNK23V4YGg4aM2V0DAUV1js-UF0jR03LzmREQ94_VtplQC4iy7mhz79WjDm0wWHnQ-wYDPaTB0ITrtoDSxDsBEanHA1tI9LQXzF7hMagn-XCEMVN8UMLVidbS0OsBJGDX0g4kjOWTrkP0cBSgQOt2wzLQJhM7-jL0c4DRU64Eo_88HKBVQrJPOYnH4QAVOX7F1lzz0RlAc-JzMAOoHocBFGgvoVK21VqIsb1BjPxTNkZdkX-cHEz-UW22TQ10s42AYEKH2Ai4T_3xH5L6IwbqjzU5d_UFMTRDCUy_K1PspN4Ept4Ez7qJT_Bcuzqhj8AL0CxJB5vmF4dYFaDv-MhYwAe2Hw6l7yg6fTDC-dDHGUyAzF3wYIGAR0_G3DGUuBuxPMyQf9oYOSDt2pklG04-jJ3ksibtdjRdSdpF_oRRIn3KKnaCa2k73sdPSB6axoOFCjwidVNelBo4Cs0U5P510AHh-jSfepIKj5GeyS_Oq6hlReAxoScsqCeEZkC4efKhLB6zsaEdbSHHsXhMMyCsrwMYAfwkI4HHaHhsBk-OBVFwbAZv0kwJW-KBmvg64QmumZ1Sr6LhfF1zDYyvK8_xmfRU2ENh43ydHgBKbyCA4K0fdShfF4wy_Oggui7S0nWGyA0lpJ4g_Kh0nTmCPAZLZM7gDx_v5MPmbbpsnWFUDCzFYf1PwNbxJ10H9XBsXdO2sWPrmIHBPngZ-tk69ZQrwbTjLD8QW2duOQO2zirx2KeHBg5YHMzW0Qdg68a27g9l68xJzsFs3cDxikPZOtyRjBulUEPHJ81dQEjYhTZ2XRN29HDCjmgJu6HsMCIgIOyojYD7hJ15N8dzJuyYgbALrGf16P-7Yb1wxLBeXa1YN-Iwtk-MjCV8YKvhULbvQWLJWGwfSvgdkiHhyyHIkxF-gTh-eAkMrX8b79vl_AQ5rvarACQ6AQhElzDQhhdlKl3B7m6zhN1aSFjFl7Mku0k3WdLNxLX36qZFE1qoJFlcJ5X-svR2O0_-uk3n5bnVnx_KC5VfLJIsr47S6o-3m-ZQ5SV3O-73r0S7V6L7VwpbV6Lls-baReAiQNytHGejkhhKLQmYaca8iAXux31huaW0jBrF3ST513T7xVnFebKZ302dgNTFeHPka7zMO7pYJFmyXcar5X_H-51dFbR_WcqxTebJ8r9KYox5UckvNsebqNucoHizvbA5Y51khRL3TwqURm2B1KmNhB21BXZq42K42lTTT9OpTRJEbbLZ3GpSG_dIuafMrDY1QG1CpzYY_qubtdQmWFdtDEUpN6NUdK_E8QVgR1oAjuifU9xscZvltF_3QmeyAuyTAPaq7LQlh_s0irg0RoMxLs0468UBNiPS8WfV-OJwSWl0JH-G4ZIpHJdhhIFytykWswuqUxd4G0Vxo7a6ZFddwgZGbDSMEG2FqK6UQFTFXkUDdDUk31GirajITk_SqCZQWYTDdkTbbTEZmtXxjjlwOzE76EHNAUNP8-oAA3w4ahESc6rs1YBEYJBFyI5LpcCnShw6_EgRSGARCFcV5mYqO0K0RHU-Rjf-0NISAA6uJTU88mAk-JgBj-HzHfsCMgAZXEBGHiHg4OHmICtgY3QEoBLYQOVBokyfU1GoU-HHciqqoymQvuCaUoPjzM6WjhlnDJiBcaaTpTGQduBidkAzOs4wzCAEahABHmUG1E2DDCLoRBkG_KeyYCMwg-DYRu0x84sGsqzPOXBQyeESdhiI0bZQVy4_hAMVgKXBddShG8Y7UCzXwGvdx9cRoGRClFuIEG4h7F4qwtNgc0wHE0Q1gWOcIBzhhQU17KHV7SHZl1OCaIPLySxSWAx6zbD8D2FXEvgnXEk8OE6e3zQoxxTJj68kkOHRHv4dIeADyEkDdrV9MYZcDOTnFOccKUI6BpD27aGXzLwv3Ap8fM_ABr9fqkN3BCDt6BGUmQs3O9egsJDT7F96LmavAJ_doyZhUf2hzkGFGAvwzLQEsn0KaKUWBIVFkwnVUogVyQHHrQkjGgUTfZriZSfJFngKpB4U8AltdxWY3RUI7xQvs8ytTIjhZsJTo3aqFNbbiyiqdko9ogKMD5dBf7FVkoL97xSpb9YuSGzVhvRE4a4xgfVLxg2SUNNUokZe4inS4Rw4jN099IxNM5MxxE4izE6aYXuTnRAvKndamO1kQEON60DKQUOtvlm74ICZBajK2lANzVCFLhJUL-P7mcga4H0rgdfBouwwmfRPB8CU6WDKQJuvuFFL99BL4uoyNzStPBvDou5uxsaoLYxC2r3FHNOWlkICHFJxozYJD9MUXF1IVxRutDx-A9j4tnSQaYiwKyrM0HvKNZu2DAYkNG_FXdlhbRkdhHoZeVhi4WqySe8RAKHjE8-MdGOg8O_REdLasRqbGFfrGTY-6cZyW1ICV8pA5T6QYT6eJdAHNIVy05o1SQ3ic4-WEJb6EWxhZC9TgMy3R0ornhlznnJ8YwZLASUL-8xhUFemm_mBjJnhBBVDCCoBqBYGCKqhbLMVAqXEQpbESQSKJd6itzjWZjK9dDWcHsQ1hfDVkJd_NiiU0NfgYloxzggKccYZR-HjM84wbgHqrY1BgfC60PHhDBWTyMVA3sBwCochFE4AXQ1enCOMs6V3QH3yAxKx5bsHrTlGkND26AkhrKFvOPKokWFiv1dGQDj0yGjFNo92DM8sbVegAmQ4LWPFNmNaCjHEUPnMJvMUzDvwhjlDOuYwMuOlkg3TTIhZ5RQdhlyj8zxexPAhL1Zvf0T5K53qGVGa_x2zuF27qLDVmtXmGzFWbaxHbUHJz5nVRgeojejURiMwsF7frq02GPl7KB6LJizFdsSO5OdDZpjHpgq80LkQuDstJ-BeF7y5zpHmOoghvGfnkploBs0NtLcxjgo0vc9Fw3p29zaAONAjqQ1HjPgkikaBoIdRF1jXcRCjPpAjFp3GIwUJVI-6rHbOIM6IokQQx8sOEaAdiCGcut4Twf9bodOBoBCUPVXa8GL0ARghbihGdS_kaYkJnG2PmFZzIGar4NiE2DMbfmIgjvfoyGoPAAIddISVPrMpEAb9MT4rY0M0Y5aE-pcechGjuVjQS3NppxD6aC4OQ3TP7JXNRDRmTlgvuMecDlSUjpPv1RMoYHr0hLDVcKs-9mKUcVO64_ozArCBHKemOEJNSRjk8d1KVlwzVqihXLPAHTo65BH0Mvzl29SHvMKjpSkIwp59XTaz0Vhths5GPzcSFvr0nk2QZqoasm4SKyfGvSxj-PtcWmJCTwOItzYGFcLowmwB56c4MjYUQO-AkzgcIXECmOv17Huw4Zox7xCiMfoB0z06imGE7xjo4W1skmLMN6DzrM8sK1awQMK1hLDVwDeEmG8YVyEN3UPT8Q0KNGgETs7o6ObdWBuIzwJvLAuksUy-f_TcT6v06-Vy4U5dORfBlVDxhAp6NRFXn9QkpuHVhEaLT0ot1IKTohj8tIqvM3f6h3v-Of1aXvbi7ibJ3OmneJUlnvs-_pL8nOTJdr3cLLN8Oa-PfP_-L_8XAAD__112QqU=
```
</details>

---

### CTE (Common Table Expression)

#### EXPLAIN

```sql
EXPLAIN
WITH t AS MATERIALIZED (
  SELECT ol_i_id, sum(ol_quantity) AS qty
  FROM order_line
  WHERE ol_w_id = 0 AND ol_d_id = 1
  GROUP BY ol_i_id
)
SELECT ol_i_id, qty
FROM t
WHERE qty = (SELECT max(qty) FROM t);
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> WITH t AS MATERIALIZED (
                                 ->   SELECT ol_i_id, sum(ol_quantity) AS qty
                                 ->   FROM order_line
                                 ->   WHERE ol_w_id = 0 AND ol_d_id = 1
                                 ->   GROUP BY ol_i_id
                                 -> )
                                 -> SELECT ol_i_id, qty
                                 -> FROM t
                                 -> WHERE qty = (SELECT max(qty) FROM t);
                                                                 info
--------------------------------------------------------------------------------------------------------------------------------------
  distribution: local

  • root
  │
  ├── • hash join
  │   │ estimated row count: 1
  │   │ equality: (sum) = (max)
  │   │ right cols are key
  │   │
  │   ├── • scan buffer
  │   │     estimated row count: 26,183
  │   │     label: buffer 1 (t)
  │   │
  │   └── • group (scalar)
  │       │ estimated row count: 1
  │       │
  │       └── • scan buffer
  │             estimated row count: 26,183
  │             label: buffer 1 (t)
  │
  └── • subquery
      │ id: @S1
      │ original sql: SELECT ol_i_id, sum(ol_quantity) AS qty FROM order_line WHERE (ol_w_id = 0) AND (ol_d_id = 1) GROUP BY ol_i_id
      │ exec mode: discard all rows
      │
      └── • buffer
          │ label: buffer 1 (t)
          │
          └── • group (hash)
              │ estimated row count: 26,183
              │ group by: ol_i_id
              │
              └── • scan
                    estimated row count: 30,213 (1.0% of the table; stats collected 38 minutes ago)
                    table: order_line@order_line_pkey
                    spans: [/0/1 - /0/1]
(36 rows)

Time: 3ms total (execution 2ms / network 1ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
WITH t AS MATERIALIZED (
  SELECT ol_i_id, sum(ol_quantity) AS qty
  FROM order_line
  WHERE ol_w_id = 0 AND ol_d_id = 1
  GROUP BY ol_i_id
)
SELECT ol_i_id, qty
FROM t
WHERE qty = (SELECT max(qty) FROM t);
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> WITH t AS MATERIALIZED (
                                 ->   SELECT ol_i_id, sum(ol_quantity) AS qty
                                 ->   FROM order_line
                                 ->   WHERE ol_w_id = 0 AND ol_d_id = 1
                                 ->   GROUP BY ol_i_id
                                 -> )
                                 -> SELECT ol_i_id, qty
                                 -> FROM t
                                 -> WHERE qty = (SELECT max(qty) FROM t);
                                                                 info
--------------------------------------------------------------------------------------------------------------------------------------
  planning time: 1ms
  execution time: 45ms
  distribution: local
  plan type: custom
  rows decoded from KV: 30,457 (2.3 MiB, 1 gRPC calls)
  regions: local

  • root
  │
  ├── • hash join
  │   │ sql nodes: n3
  │   │ regions: local
  │   │ execution time: 1ms
  │   │ sql cpu time: 1ms
  │   │ actual row count: 4
  │   │ estimated row count: 1
  │   │ equality: (sum) = (max)
  │   │ right cols are key
  │   │
  │   ├── • scan buffer
  │   │     sql nodes: n3
  │   │     regions: local
  │   │     execution time: 2ms
  │   │     sql cpu time: 2ms
  │   │     actual row count: 26,212
  │   │     estimated row count: 26,183
  │   │     label: buffer 1 (t)
  │   │
  │   └── • group (scalar)
  │       │ sql nodes: n3
  │       │ regions: local
  │       │ execution time: 418µs
  │       │ sql cpu time: 417µs
  │       │ actual row count: 1
  │       │ estimated row count: 1
  │       │
  │       └── • scan buffer
  │             sql nodes: n3
  │             regions: local
  │             execution time: 2ms
  │             sql cpu time: 2ms
  │             actual row count: 26,212
  │             estimated row count: 26,183
  │             label: buffer 1 (t)
  │
  └── • subquery
      │ id: @S1
      │ original sql: SELECT ol_i_id, sum(ol_quantity) AS qty FROM order_line WHERE (ol_w_id = 0) AND (ol_d_id = 1) GROUP BY ol_i_id
      │ exec mode: discard all rows
      │
      └── • buffer
          │ sql nodes: n3
          │ regions: local
          │ execution time: 3ms
          │ sql cpu time: 3ms
          │ actual row count: 26,212
          │ label: buffer 1 (t)
          │
          └── • group (hash)
              │ sql nodes: n3
              │ regions: local
              │ execution time: 16ms
              │ sql cpu time: 15ms
              │ actual row count: 26,212
              │ estimated row count: 26,183
              │ group by: ol_i_id
              │
              └── • scan
                    sql nodes: n3
                    kv nodes: n1
                    regions: local
                    KV time: 19ms
                    KV rows decoded: 30,457
                    sql cpu time: 7ms
                    actual row count: 30,457
                    estimated row count: 30,213 (1.0% of the table; stats collected 38 minutes ago)
                    table: order_line@order_line_pkey
                    spans: [/0/1 - /0/1]
(78 rows)

Time: 47ms total (execution 47ms / network 1ms)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
WITH t AS MATERIALIZED (
  SELECT ol_i_id, sum(ol_quantity) AS qty
  FROM order_line
  WHERE ol_w_id = 0 AND ol_d_id = 1
  GROUP BY ol_i_id
)
SELECT ol_i_id, qty
FROM t
WHERE qty = (SELECT max(qty) FROM t);
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyklFFP2zAQx9_3Kax7aiRXjZMyRiQksjUbmVrK2k6wTagy8TVYS-PWdgQI9btPThi00eiG9ujz-fc7_2PlAcy6gAiSy_NhnJ6RziCdzqZfhh65SGenxJJ4SkbxLJmk8TD9ngxIZ5oMkw8zooq5nEtBiamWHVXM1xUvrbT3njuxtvfk42Q8IkoL1PNClkguTpNJQlzr7VwKckx8j8Rng7oimgrzyKfJ-Os5ef_tN98jbd8T2z4iXeH4aa4lv-us3RhNjwcUSiXwjC_RQPQDQriisNIqQ2OUdqWHuiEVdxD5FGS5qqwrX1HIlEaIHsBKWyBEUKiMF8RkvCTX1WKBmvg9HygItFwW9aENBVXZZ4SxPEeI2JYzHUDkb-j_aFmP7WhhXNmInATwkj9o-dlr_HGea8y5VboX7GpH8WXnhHkvasOWNnhR-2yryvrRoGgH-_eWP8x-ys3NZyVL1L1wd_YCF7ZzEnjHWuY3tr4GfcyR0T1R9lt3Cl8T5QTNSpUG_-nR-C1Tl7kbosixScyoSmd4rlVW9zbLcQ2qCwKNbXbDZpGW9RZzBo18-fQStklsLynYIfnbJL9NCl4xU7BNCtqkcC-pv2-mKwqLQrlfDkTgM-5zFNjNjlB0-_13Wfeoz8KuuD7sHx4s0H8rDsAd4Llxn216o25r7Ox-5UJf8MIghRH_iQO0qJeylMbK7HFns3nzKwAA___637cP
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
WITH t AS MATERIALIZED (
  SELECT ol_i_id, sum(ol_quantity) AS qty
  FROM order_line
  WHERE ol_w_id = 0 AND ol_d_id = 1
  GROUP BY ol_i_id
)
SELECT ol_i_id, qty
FROM t
WHERE qty = (SELECT max(qty) FROM t);
```

<details>
<summary>Result</summary>

```sql
Diagram 1 (subquery): https://cockroachdb.github.io/distsqlplan/decode.html#eJyUVGFv2kgQ_X6_YjSfQFoCa0MClipBCXdFFyAC0qp3QmixB3cV22u8awUU8d9PazuEo03UfLG8b96-mfc88jPqXYQefhsvv4CBwQImg-VoPh7cjf8Z3UJtMbobDZegorVcy4CBzuOaita7XCRGmkPd3tiZA_w5n01AZQFl60gmBN--jOYjsNSntQzgE7TqMJjeFkhQIrwOf81nD_fw-fuLfh0u-520TSVpgU-nuWKxr-3sGCWnjgwTFdBUxKTR-xddXDFMM-WT1iqz0HNBGAd79FoMZZLmxsIrhr7KCL1nNNJEhB4uxSaiOYmAsmYLGQZkhIwK2Vej_dfXdfpIB2Q4VFEeJ9qDyiqDKgX2aussQmS4SIXlNxu8yRv26SDDWW486Lus30aGf38FO7b2IOHlMaNQKnsrUr6ISszImDzg7VhXHPWkISBfBRR44LZYu3NTVjYHQxoyEoEHzpULE_m5LITz-yH4Ioq0B1WnVMjshXvSmHwdDkEbSsFXeWKgRnvTlImpv3CaLme8d32iEj3-TOVN2yMWe4gpVtkBRGTtGCrGaldj6V0EfppX9kp3G2H8H6RB5Sa1Qbn2CxV-X5Fi1NWRYQlVn1kbERJ6_GwvxrfotY7s91djEIYZhcKorDBwthl9ex5Mv6-ns-V6-nB3V-tzu5WLh0mt79g32pOfG6mSyk-38PPrDG6uOlUGtm5zMBSnEEj9CLkWIXnQgp8j6v4yIuf6MiLnmjnceTMi5yIi_pGIirWETb7dUgatYqPPYroMof1OCPyq95FF6HzQpXvh0vmIyznpVCWa_ufurU6ti04NflwxpCCk8sekVZ75dJ8pv-CWx1khVAABaVNWeXkYJy8lbTIS8WmPz5X4u0rO20r8Usl5V8l9b6YVw22k7E8QPeTC7XR5x2nc9Pi20W45fqO37fBGr7u97nU7m3bgb9FeEKG2YS9-qKdCdnlIbVRbEWliOBGPdEuGslgmUhvpV5Xj8Y__AgAA___7GyoK
Diagram 2 (main-query): https://cockroachdb.github.io/distsqlplan/decode.html#eJy8ldFu4jgUhu_3KaxzBVIQsZO2NFKl0oXdsltKRVl1d0cImeQErElisB0VVPFY8wLzZCMnDIWUMqpGmsv8Puf3-X4fxAvoZQIBPPVGt8SQ9iPpt0fdYa991_u_2yG1x-5d9_cRkclETETkEJ2nNZlMljnPjDDruu1YmjX5YzjoE6kiVJNEZEiebrvDLrGlzxMRkSvi1kn7vlMoUanQOvlzOPjngdz8992_Tqr37bzN1tIKV7u5Ur6qLe0YZU0dHMhkhPc8RQ3BJ_Bg7MBCyRC1lspKL0VBL1pB4DogskVurDx2IJQKIXgBI0yCEEAiQ54QHfKMTPM4RkXcpgsORGi4SAp7XGGYGyEzYkSKAaGpBscmSsJFfqBNuQnnqInMzSI3AfHOwAEln18Vdu4wymC8caCUtmNpw2cIAd3j6HUgcDfOz6DQJj1EGdgZrhk4vxKKVaDoR6Das5nCGTdSNdkhS7_9b-2a1o-w-OeXX7_Y0VO-IimmUq0JT2w8BqOAUOaSv8XNG1z_vFW2VYlpFZi-y-pVWNm7rK-IeVb8pDA64Bvbzh-VHAnsluv5X1JkqJreYWAJxqZ2zepXSszmZptduRHUOboULZ-dCtI_nuOu683mVHP0383Rr-TofWRnhqgXMtNYzfPoTW7lpga1qWI0w_KVtMxViA9KhkVt-TkojAohQm3KU6_86GXFEbU3KOTpbuX3nehJJ3bg5O47uVUn9oGZ2L4Tqzp5J538UzONHYgTaf8EIADX4xd-yC8a4dk0bvhe5DYuacwbboshhq5_0YqnYBv4TNtne5zL58J2tF7Y0GOeaHSgzz9jBw2qVGRCGxFuTzab374FAAD__wypNyY=
```
</details>

---

### Recursive CTE

#### EXPLAIN

```sql
EXPLAIN
WITH RECURSIVE w(id) AS (
  SELECT min(s_w_id) FROM stock
  UNION ALL
  SELECT (SELECT min(s_w_id) FROM stock WHERE s_w_id > w.id)
  FROM w
  WHERE w.id IS NOT NULL
)
SELECT id
FROM w
WHERE id IS NOT NULL;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN
                                 -> WITH RECURSIVE w(id) AS (
                                 ->   SELECT min(s_w_id) FROM stock
                                 ->   UNION ALL
                                 ->   SELECT (SELECT min(s_w_id) FROM stock WHERE s_w_id > w.id)
                                 ->   FROM w
                                 ->   WHERE w.id IS NOT NULL
                                 -> )
                                 -> SELECT id
                                 -> FROM w
                                 -> WHERE id IS NOT NULL;
                                             info
-----------------------------------------------------------------------------------------------
  distribution: local

  • render
  │
  └── • filter
      │ filter: any_not_null IS NOT NULL
      │
      └── • recursive cte
          │
          └── • group (scalar)
              │ estimated row count: 1
              │
              └── • scan
                    estimated row count: 1 (<0.01% of the table; stats collected 5 hours ago)
                    table: stock@stock_pkey
                    spans: LIMITED SCAN
                    limit: 1
(17 rows)

Time: 3ms total (execution 3ms / network 0ms)
```
</details>

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
WITH RECURSIVE w(id) AS (
  SELECT min(s_w_id) FROM stock
  UNION ALL
  SELECT (SELECT min(s_w_id) FROM stock WHERE s_w_id > w.id)
  FROM w
  WHERE w.id IS NOT NULL
)
SELECT id
FROM w
WHERE id IS NOT NULL;
```

<details>
<summary>Result</summary>

```sql
root@cockroachdb-public:26257/tpcc> EXPLAIN ANALYZE
                                 -> WITH RECURSIVE w(id) AS (
                                 ->   SELECT min(s_w_id) FROM stock
                                 ->   UNION ALL
                                 ->   SELECT (SELECT min(s_w_id) FROM stock WHERE s_w_id > w.id)
                                 ->   FROM w
                                 ->   WHERE w.id IS NOT NULL
                                 -> )
                                 -> SELECT id
                                 -> FROM w
                                 -> WHERE id IS NOT NULL;
                                             info
-----------------------------------------------------------------------------------------------
  planning time: 1ms
  execution time: 3.1s
  distribution: local
  plan type: custom
  rows decoded from KV: 4,500,001 (1.4 GiB, 928 gRPC calls)
  regions: local

  • render
  │
  └── • filter
      │ sql nodes: n3
      │ regions: local
      │ execution time: 10µs
      │ sql cpu time: 10µs
      │ actual row count: 10
      │ filter: any_not_null IS NOT NULL
      │
      └── • recursive cte
          │ sql nodes: n3
          │ regions: local
          │ execution time: 3.1s
          │ sql cpu time: 2s
          │ actual row count: 11
          │
          └── • group (scalar)
              │ sql nodes: n3
              │ regions: local
              │ execution time: 10µs
              │ sql cpu time: 10µs
              │ actual row count: 1
              │ estimated row count: 1
              │
              └── • scan
                    sql nodes: n3
                    kv nodes: n3
                    regions: local
                    KV time: 504µs
                    KV rows decoded: 1
                    sql cpu time: 24µs
                    actual row count: 1
                    estimated row count: 1 (<0.01% of the table; stats collected 5 hours ago)
                    table: stock@stock_pkey
                    spans: LIMITED SCAN
                    limit: 1
(44 rows)

Time: 3.064s total (execution 3.063s / network 0.001s)
```
</details>

#### EXPLAIN (DISTSQL)

```sql
EXPLAIN (DISTSQL)
WITH RECURSIVE w(id) AS (
  SELECT min(s_w_id) FROM stock
  UNION ALL
  SELECT (SELECT min(s_w_id) FROM stock WHERE s_w_id > w.id)
  FROM w
  WHERE w.id IS NOT NULL
)
SELECT id
FROM w
WHERE id IS NOT NULL;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyUk19vmzAUxd_3Kaz7lEjOwr-qK0-NWqoiUdIFum7aosiBG2YVMLPNsqrKd5-AtCtIydoXJN97-J1zzeUJ1K8cXPC-3gYzPySjSz-Ko8_BmNz78TVZeBd3i8j_4pEtGfF0TGYRGUVe4F3EpODlSK22q6Z8tZjfEKVF8kDuQn8eklkQkL3uP_r7a2_hka5BftSGYSPZfnwRbfeCpkT8iITzmIR3QTB-xvO0L-zLgEIpUgxZgQrc72DDkkIlRYJKCdmUnlqBn_4B16DAy6rWTXlJIRESwX0CzXWO4ELM1jkukKUopwZQSFEznrfYdpTz9rmqHvARKFyIvC5K5e5HAwpRxZrzBCgEvOCamLDcURC1_uepNMsQXPNVSP8SXGNH355zlmUSM6aFnJr9mLPw2yqcx6vmZkbn5vigvzXwN9_jn4uE5URiUkvFfyNJNBJjavWiHDK2B8bWe4yveK5Ropza_bG7ukvOzd5qHMrgDDLY78mwQFWJUuGbpjUGThNzt6SAaYbdZipRywRvpUhabXect6C2kKLSXdfsDn753FJaIiteduc1yTxKsg6TzCHJOkqyD5OsIck-SnKOTbeksMlF-4-5sD511s7Zhk3Q2DgT5zQ9mXw6SdYTZ21a9tmJY9jrBJoXWKaazxb9FNsWGz9WzaVvWK6Qwg17wEvUKAtecqV5su_sdh_-BgAA__8vJqpi
```
</details>

#### EXPLAIN ANALYZE (DISTSQL)

```sql
EXPLAIN ANALYZE (DISTSQL)
WITH RECURSIVE w(id) AS (
  SELECT min(s_w_id) FROM stock
  UNION ALL
  SELECT (SELECT min(s_w_id) FROM stock WHERE s_w_id > w.id)
  FROM w
  WHERE w.id IS NOT NULL
)
SELECT id
FROM w
WHERE id IS NOT NULL;
```

<details>
<summary>Result</summary>

```sql
https://cockroachdb.github.io/distsqlplan/decode.html#eJyklN9u4jgUxu_3KY7OFZVMiRO20-aqXYbRoKEwAtrRahch4xwyVpM4YztLq4rH2hfYJ1vlD_2Tlu5Wc4Pkz18-nx9f4nu0PxIM8dto8Rlmw8HVbD66HsIWOio6gos5dObD8XCwgFRlHbvarkr502x6CdZpeQNXk9F0AhfjMTS-__B_-zycDaHegD8LzwsItscPpm1jKCUYzWEyXcDkajw-2ser6LnxuQ0ZZjqiiUjJYvgHBrhkmBstyVptSum-MoyiWww9hirLC1fKS4ZSG8LwHp1yCWGIC7FOaEYiItPzkGFETqikiq1QzqvfVX5Dd8hwoJMizWzYoCHDeS7KdRcZjlWqHHBk-OUayvNtCFlQLw3FSpfGREuR1JpTKYVw2uf__G0bl95aiEjqiKJwn7S-c2TBkIhCCPocfqvlePZ1AFIkiX1w5kKZvbOULq8HA7COcpC6yBx06Nb1VOaOQuC9RwPRzUuD3_ORYSpuIaVUmzsQSTm6KwfzPfiiyjHsjwRkXjQkflCDrIWT38mCLlxeuHqUiuxRWO4Y1qumFutETBjyJz2OPmLo7dj_r_Iijg3FwmlTwT1p8mLy-2oyXazKl6dzzo-QId2SLJzSWTM879fDv07MXyfeP_QTxH6LmL-HuHqZwJAsjFV_EUhH4FXFPYFvk_rHvx4GPVTtsf8aZ_8F52HQoAXqvwf0k0ocGTK94DlbrYdwzlv3w4t6m4-s1R9_vb-XXN5Brn6LK3gP14xsrjNLz6gOneS1Tury3ZIhRTHVV57VhZH01WhZeevltAqqhIisq3d5vRhl-y3rDIn04Yt7msTfTPIPJ_F2kv9mUnA4yW8nBW8m9d-iWzLcJLq6vEOUkRf5m82mK-RJ0O2frfvd9al32j05OeOnHl-fffiwxvIBEduytvl3va1iF3d5-advRGKJ4aW4oY_kyKQqU9Yp2ezsdr_8GwAA__8_UmcR
```
</details>
