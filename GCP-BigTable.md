* Originally used by Google for web search index.

<img src="https://github.com/dennisholee/notes/blob/master/bigtable-instanceclusters.jpg" width="400"></img>


<img src="https://github.com/dennisholee/notes/blob/master/bigtable-design.png" width="400"></img>

## Monitoring

[https://cloud.google.com/bigtable/docs/monitoring-instance#disk](https://cloud.google.com/bigtable/docs/monitoring-instance#disk)

CPU Metrics

| Metric | Description |
|--------|-------------|
| Average CPU utilization | If a cluster exceeds the recommended maximum value for your configuration for more than a few minutes, add nodes to the cluster. |
| CPU utilization of hottest node | 1. Use Key Visualizer tool to identify hotspots. 2. Check schema design |

Disk Usage Metrics

| Metric | Description |
|--------|-------------|
| Storage utilization (bytes) | This value affects your cost |
| Storage utilization (% max) | Based on the number of nodes in your cluster. Add nodes to the cluster if over 70% |
| Disk load (HDD Clusters only) | Experience increased latency then add nodes to the cluster to reduce the disk load percentage. |

### CPU and disk usage


### Storage per node
> Monitor storage utilization for your clusters to make sure they have enough nodes to support the amount of data in the cluster, based on the following limits:
> * SSD clusters: 2.5 TB per node
> * HDD clusters: 8 TB per node

Src: https://cloud.google.com/bigtable/quotas#storage-per-node