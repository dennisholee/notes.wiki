# Create data set and table
```
bq mk {dataset}
bq mk {dataset}.{table}
```

# Update table definition
```
bq update --expiration {seconds} {dataset}.{table}
bq update --schema name:STRING {dataset}.{table}
```

# Describe table
```
bq show --schema {dataset}.{table}
bq show {dataset}.{table}
```

# Loading data
```
bq load --autodetect {dataset}.{table} gs://{bucket_name}/{data_file}`
bq load --autodetect --time_partitioning_type DAY {dataset}.{table} gs://{bucket_name}/{data_file}
```

# Query table
```
bq query 'select _PARTITIONTIME AS pt, string_field_0 , string_field_1 ol2, string_field_2 ol3 from mydataset.sample'
```

# Expiration
## Table expiration
```
bq mk --expiration {seconds} {dataset}.{table}
```

## Partition expiration
```
bq mk --time_partitioning_type DAY --time_partitioning_expiration {seconds} {dataset}.{table}
```

## Query partitioned table
```
# Create sample file
for l in {a..z}; do echo "2019-01-03 00:00,${l}1,${1}2,${l}3"; done > sample.dat.2019-01-03

# Load sample file to cloud storage
gsutil mk gs://{bucket_name}
gsutil cp sample.dat.2019-01-03 gs://{bucket_name}

# Create table and specify the partition column
bq mk mydataset
bq mk --time_partitioning_type DAY --time_partitioning_field ts --schema 'ts:TIMESTAMP,col1:STRING,col2:STRING,col3:String' mydataset.psample

# Load table
bq load mydataset.psample gs://{bucket_name}/sample.dat.2019-01-03

# Query partition
bq query "SELECT * FROM `freeradicals123.mydataset.psample` WHERE ts = TIMESTAMP("2019-01-04") LIMIT 10"
```
