# Computing
![](https://github.com/dennisholee/notes/blob/master/Compute%20Options.png)

## VM Lifecycle
![](https://github.com/dennisholee/notes/blob/master/VM%20Lifecycle.png)

## Kubernetes Cluster Management 
**List enabled services**
`gcloud alpha services list` 

**Create Kubernetes Cluster**
`gcloud container clusters create mycluster --zone=asia-southeast1-a --machine-type=f1-micro --num-nodes=3`

**Add node pool**
`gcloud container node-pools create tnodepool --zone asia-east2-a --num-nodes 3 --machine-type f1-micro`

**List Kubernetes Cluster**
`gcloud container clusters list`

Error

 ERROR: (gcloud.container.clusters.create) ResponseError: code=403, message=

        (1) insufficient regional quota to satisfy request: resource "CPUS": request requires '9.0' and is short '1.0'. project has a quota of '8.0' with '8.0' av
ailable
Check whether "region" flag is used as this may mean multiple zone replication and cause quota issue:

 ERROR: ImagePullBackOff

Invalid image specified.
View deployment `kubectl describe deployment {deployment_name}`
```
kubectl describe deployment knginx

NAME                      READY     STATUS             RESTARTS   AGE
knginx-5ff7558cfb-jqszl   0/1       ImagePullBackOff   0          15m
```
View status `kubectl describe pod {pod-name}`
```
kubectl describe pod knginx-5ff7558cfb-jqszl

...
Events:
  Type     Reason                 Age                 From                                        Message
  ----     ------                 ----                ----                                        -------
  Normal   Scheduled              15m                 default-scheduler                           Successfully assigned knginx-5ff7558cfb-jqszl to gke-ktest-tnodepool-134abd2d-bxxm
  Normal   SuccessfulMountVolume  15m                 kubelet, gke-ktest-tnodepool-134abd2d-bxxm  MountVolume.SetUp succeeded for volume "default-token-84bll"
  Normal   SandboxChanged         15m (x5 over 15m)   kubelet, gke-ktest-tnodepool-134abd2d-bxxm  Pod sandbox changed, it will be killed and re-created.
  Normal   Pulling                15m (x2 over 15m)   kubelet, gke-ktest-tnodepool-134abd2d-bxxm  pulling image "gcr.io/nginx:v1"
  Warning  Failed                 15m (x2 over 15m)   kubelet, gke-ktest-tnodepool-134abd2d-bxxm  Failed to pull image "gcr.io/nginx:v1": rpc error: code = Unknown desc = Error response from daemon: Get https://gcr.io/v2/nginx/manifests/v1: denied: Token exchange failed for project 'nginx'. Please enable or contact project owners to enable the Google Container Registry API in Cloud Console at https://console.cloud.google.com/apis/api/containerregistry.googleapis.com/overview?project=nginx before performing this operation.
  Warning  Failed                 15m (x2 over 15m)   kubelet, gke-ktest-tnodepool-134abd2d-bxxm  Error: ErrImagePull
  Normal   BackOff                5m (x47 over 15m)   kubelet, gke-ktest-tnodepool-134abd2d-bxxm  Back-off pulling image "gcr.io/nginx:v1"
  Warning  Failed                 22s (x69 over 15m)  kubelet, gke-ktest-tnodepool-134abd2d-bxxm  Error: ImagePullBackOff
```

Docker Management
Register auth

gcloud auth configure-docker


## Compute Engine

### Summary of Disk Option
![](https://github.com/dennisholee/notes/blob/master/Summary%20of%20Disk%20Options.png)

### Stopping compute engine
* Instance not found
```
gcloud compute instances stop instance-1
Did you mean zone [asia-east1-a] for instance: [instance-1] (Y/n)?  Y

ERROR: (gcloud.compute.instances.stop) HTTPError 404: The resource 'projects/{project}/zones/asia-east1-a/instances/instance-1' was not found
```
Check zone is correct `gcloud compute instances stop instance-1 --zone asia-east2-a`

### Create Image Snapshot
1. Stop instance `gcloud compute instances stop {instance name} --zone {zone}`
Note:
List instances `gcloud compute instances list`

2. List instance images `gcloud compute disk list`

3. gcloud compute disks snapshot {instance_name} --snapshot-names {snapshot_name} --zone {zone}

### Firewall

#### Create firewall rule and assign to compute instance
1. Create firewall `gcloud compute firewall-rules create my-http-rule2 --target-tags my-http-rule2 --source-ranges "0.0.0.0/0" --allow tcp:80`

2. Assign tag to instance `gcloud compute instances add-tags tagged-instance --tags my-http-rule2 --zone asia-east2-a`

#### List firewall rule
`gcloud compute firewall-rules list`

#### Delete firewall rule
`gcloud compute firewall-rules delete {firewall-rule}`

## Enable Serial Console
NB: For bootstrap issues etc.
```
gcloud compute instances add-metadata {instance_name} --metadata serial-port-enable=1 --zone asia
-east2-a
```

## App Engine

### Read permission error
```
ERROR: (gcloud.app.deploy) Error Response: [7] The user bookself-project-######@appspot.gserviceaccount.com must have permission to read the image at eu.gcr.io/bo
okself-project-######/appengine/default.20181115t105853:latest
```
Grant access "editor" permission to service account `gcloud projects add-iam-policy-binding ${DEVSHELL_PROJECT_ID} --member serviceAccount:bookself-project-######@appspot.gserviceaccount.com --role roles/editor`


# GCP Projects 
**Create Projects**

`gcloud projects create --name`

**List projects**
`gcloud projects list`

**Set project**
`gcloud config set project`

**Regions List regions**
`gcloud compute regions list`


## GCP Configuration

**Display configuration**
`gcloud config list`

## GCP Compute
**List machine types**
`gcloud compute machine-types list`

**List standard images**
`gcloud compute images list`

**Create compute instance**
`gcloud compute instances create --machine-type=f1-micro --zone=asia-southeast1-a`

**GCP Quota**
`gcloud compute project-info describe`

Google Storage

## Cloud Storage
**Make bucket**
`gsutil mb -l {location} -p {project ID} gs://{global unique name}`

Location: https://cloud.google.com/storage/docs/bucket-locations

**List storage (buckets)**

`gsutil ls -p project_id -l`
`gsutil ls gs://`

## Cloud SQL
![](https://github.com/dennisholee/notes/blob/master/Choosing%20Cloud%20SQL.png)

### IAM 
![](https://github.com/dennisholee/notes/blob/master/sa-flowchart.png)
**List IAM details**
`gsutil iam get gs://$DEVSHELL_PROJECT_ID`

**Remove user access**
`gsutil iam ch -d allUser gs://$DEVSHELL_PROJECT_ID`

**List iam details
`gsutil iam get gs://$DEVSHELL_PROJECT_ID`

**Add user access**
`gsutil iam ch user:{user_act}:objectViewer gs://$DEVSHELL_PROJECT_ID`

To list roles:
`gsutil beta iam roles list`

**Create Service Account**
```
gcloud iam service-accounts create storecore --display-name {service_ac_name}
```
```
gcloud iam service-accounts add-iam-policy-binding {service_ac_name@email} --member='serviceAccount:{service_ac_name@email}' --role='roles/editor'
```
```
gsutil iam ch serviceAccount:{service_ac_name@email}:objectCreator gs://${DEVSHELL_PROJECT_ID}_1
```

### ACL 
**List ACL details**
`gsutil acl get gs://testbucket`

**Add user access**
`gsutil setacl public-read gs://$DEVSHELL_PROJECT_ID/hulk.png`

**Copy web content to bucket**
`curl http://{website} > {local staging file}`
`gsutil cp {local staging file} gs://{testbucket}`

**Grant access**
`gsutil iam ch user::objectViewer,objectCreator gs://testbucket/`

**Remove access**
`gsutil iam ch -d user::objectViewer,ObjectCreator gs://testbucket/`

**Enable CDN for bucket**
`gcloud compute backend-buckets create {bucket name i.e. static-bucket} --gcs-bucket-name $DEVSHELL_PROJECT_ID --enable-cdn`

# Network Load Balancer
![](https://github.com/dennisholee/notes/blob/master/Choosing%20Load%20Balancer.png)
![](https://github.com/dennisholee/notes/blob/master/Selecting%20Load%20Balancing%20Service.png)
1. Reserve IP address
`gcloud compute addresses create {ip address name} --region {location i.e. asia-east2}

To verify
`gcloud compute addresses list`

2. 

# VPC

## Cloud Interconnect
![](https://github.com/dennisholee/notes/blob/master/interconnect-baybridge-flowchart.svg)
![](https://github.com/dennisholee/notes/blob/master/Dedicated%20Interconnect%20Decision%20Tree.png)

Expand network (CIDR)
```gcloud compute networks subnets \
expand-ip-range {SUBNET_NAME}  \
--prefix-length {New Range} \
--region {Region}
```

# Authentication 
![](https://raw.githubusercontent.com/dennisholee/notes/master/Authentication%20Options.png)

# Deployment Manager

## Sample JINJA File

```
resources:
- name: the-first-vm
  type: compute.v1.instance
  properties:
    zone: us-central1-f
    machineType: https://www.googleapis.com/compute/v1/projects/{project}/zones/us-central1-f/machineTypes/f1-micro
    disks:
    - deviceName: boot
      type: PERSISTENT
      boot: true
      autoDelete: true
      initializeParams:
        sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/global/images/family/debian-9
    networkInterfaces:
    - network: https://www.googleapis.com/compute/v1/projects/{project}/global/networks/default
```
To execute ` gcloud deployment-manager deployments create onevm3 --config one-vm.yaml`
Sample output:
```                 
The fingerprint of the deployment is hP3camY6tt4C0zWohgcCwQ==
Waiting for create [operation-1543237971364-57b91171648a1-9387d8c0-55eeebee]...done.
Create operation operation-1543237971364-57b91171648a1-9387d8c0-55eeebee completed successfully.
NAME          TYPE                 STATE      ERRORS  INTENT
the-first-vm  compute.v1.instance  COMPLETED  []
```