# Web portals

* Hadoop cluster `http://{MASTER_VM_IP}:8088`

* Hadoop Administration interface `http://{MASTER_VM_IP}:9870`

# Command Lines

* List clusters `cloud dataproc clusters list --region {REGION_NAME}`

* Get attached bucket name `gcloud dataproc clusters describe dataproc-cluster --region us-central1 --format "value(config.configBucket)"`

* Get cluster's Cloud Storage and Compute instance details
```
# List bucket content (Refer to get bucket name command above)
gsutil ls -r gs://{BUCKET_NAME}

# List compute instances
gcloud compute instances list
```

# Secure access to master

## Add firewall rule to restrict access
1. Add network tag
```
gcloud compute instances add-tags {CLUSTER_MASTER_VM} --tags {TAG_NAME} --zone {ZONE}
```

2. Verify tag applied successfully
```
gcloud compute instances describe {CLUSTER_MASTER_VM} --zone {ZONE} --format "value(tags)"
```

3. Add firewall rule
```
gcloud compute firewall-rules create {FIREWALL_RULE_NAME} --direction ingress --action allow --target-tags {TAG_NAME} --source-ranges "{RESTRICTED IP}/32" --rules "tcp:9870,tcp:8088"
```

4. Verify configuration
```
gcloud compute firewall-rules describe {FIREWALL_RULE_NAME}
```