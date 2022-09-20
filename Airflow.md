
* Airflow scheduler follows the heartbeat interval and iterate through all DAGs and calculates their next schedule time and compare with wall clock time to examine whether a given DAG should be triggered or not.
* `start_date` is simply the date a DAG should be included in the eyes of the Airflow scheduler

Src: [https://towardsdatascience.com/airflow-schedule-interval-101-bbdda31cc463](https://towardsdatascience.com/airflow-schedule-interval-101-bbdda31cc463)

* backfilling allows you to execute a new DAG for historical schedule intervals that occurred in the past


# Development

## Installation
```
apt update
apt install python3-pip
pip install apache-airflow
```

## Common Commands
Get airflow environment config `airflow info`

Get airflow environment config for DAG folder `airflow info | grep dags_folder`

Get list of DAGS `airflow dags list`

Get list of task under a DAG `airflow tasks list {DAG_ID}`

Test DAG's task `airflow tasks test {DAG_ID} {TASK_ID} now` or `airflow tasks test {DAG_ID} {TASK_ID} {YYYY-MM-DD}`



# Airflow Configuration

* `scheduler_heartbeat_sec`