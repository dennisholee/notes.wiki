# GCloud Commands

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

# Interleaving tables

Interleaving means creating a parent child relationship between two tables.
