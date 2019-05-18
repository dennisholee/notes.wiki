# GCloud Commands

Use Spanner over Cloud SQL for the following reasons:
* Data sizes exceeding 10 TB
* Heavy usage, with QPS (queries per second) exceeding 5K
* Users in multiple regions (spanner has replication across regions, Cloud SQL is regional)

## Instance management
### Create a new instance

```shell
gcloud spanner instances create {instance_name} --config regional-asia-east2 --description new_spanner_instance --nodes 3
```

### Describe instance

```shell
gcloud spanner instances describe {instance_name}
```

## Database management

### Create database

```shell
gcloud spanner databases create {database_name} --instance {instance_name}
```

## DML

### Create table
```bash
gcloud spanner databases ddl update {database_name} --instance {instance_name} --ddl 'create table student(name string(100)) PRIMARY KEY(name);
```

# Interleaving tables

Interleaving means creating a parent child relationship between two tables.
Identical to referencial integrity (PK, FK).
