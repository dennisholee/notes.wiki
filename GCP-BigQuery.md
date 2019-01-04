`bq mk {dataset}`

`bq mk {dataset}.{table}`


```
bq update --expiration {seconds} {dataset}.{table}
bq update --schema name:STRING {dataset}.{table}
```

```
bq show --schema {dataset}.{table}
```

```
bq show {dataset}.{table}
```

```
bq load --autodetect {dataset}.{table} gs://{bucket_name}/{data_file}`
bq load --autodetect --time_partitioning_type DAY {dataset}.{table} gs://{bucket_name}/{data_file}
```

```
bq query 'select _PARTITIONTIME AS pt, string_field_0 , string_field_1 ol2, string_field_2 ol3 from mydataset.sample'
```