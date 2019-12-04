# GCP Services

List services along with status
```sh
gcloud services list --available --format 'table(config.name,config.title,state)' 
```
<details>
  <summary></summary>
  <pre>
gcloud services list --available --format 'table(config.name,config.title,state)' | head
NAME                                                  TITLE                                               STATE
abusiveexperiencereport.googleapis.com                Abusive Experience Report API                       DISABLED
acceleratedmobilepageurl.googleapis.com               Accelerated Mobile Pages (AMP) URL API              DISABLED
accessapproval.googleapis.com                         Access Approval API                                 DISABLED
accesscontextmanager.googleapis.com                   Access Context Manager API                          DISABLED
actions.googleapis.com                                Actions API                                         DISABLED
adexchangebuyer-json.googleapis.com                   Ad Exchange Buyer API                               DISABLED
adexchangebuyer.googleapis.com                        Ad Exchange Buyer API II                            DISABLED
adexchangeseller.googleapis.com                       Ad Exchange Seller API                              DISABLED
adexperiencereport.googleapis.com                     Ad Experience Report API                            DISABLED
  </pre>
</details>

Enable services
```sh
gcloud services enable {config.name}
```

# Computing
![](https://github.com/dennisholee/notes/blob/master/Compute%20Options.png)

## VM Lifecycle
![](https://github.com/dennisholee/notes/blob/master/VM%20Lifecycle.png)

## Kubernetes Cluster Management 
**List enabled services**
```
gcloud alpha services list
``` 

**Create Kubernetes Cluster**
```
gcloud container clusters create mycluster --zone=asia-southeast1-a --machine-type=f1-micro --num-nodes=3
```

**Add node pool**
```
gcloud container node-pools create tnodepool --zone asia-east2-a --num-nodes 3 --machine-type f1-micro
```

**Resize node pool**
```
gcloud container clusters resize ktest --size 2 --node-pool tnodepool --zone asia-east2-a
```
**Enable node autoscale**
```
gcloud container clusters update ktest --zone asia-east2-a --enable-autoscaling --max-nodes 4
```
**List Kubernetes Cluster**
```
gcloud container clusters list
```

**View application (pods) logs**
```
kubectl logs -l app={pod_name}
```

**Import GCP Service Account key**
Import the account key to container cluster
```
# Create the service account
gcloud iam service-accounts create sv-dev-ac --display-name sv-dev-ac
gcloud iam service-accounts list

# Create service account key
gcloud iam service-accounts keys create sv-dev-ac.json --iam-account sv-dev-ac@${DEVSHELL_PROJECT_ID}.iam.gserviceaccount.com --type json

# Import service account key
kubectl create secret generic my-dev-ac --from-file sv-dev-ac.json --type json

kubectl get secrets my-dev-ac -o=json
```
Sample output:
```
{
     "apiVersion": "v1",
     "data": {
         "my-dev-ac.json": <<base64 encoded key>>
     },``
     "kind": "Secret",
     "metadata": {
         "creationTimestamp": "2019-01-02T02:32:04Z",
         "name": "my-dev-ac",
         "namespace": "default",
         "resourceVersion": "1753",
         "selfLink": "/api/v1/namespaces/default/secrets/my-dev-ac",
         "uid": "978c9034-0e36-11e9-864c-42010aaa0025"
     },
     "type": "json"
}
```
Note:
* The "my-dev-ac.json" value in the "data" segment will be used in the application's kubernetes file

Example case - access pubsub resources from cluster
[https://cloud.google.com/kubernetes-engine/docs/tutorials/authenticating-to-cloud-platform](https://cloud.google.com/kubernetes-engine/docs/tutorials/authenticating-to-cloud-platform)

1. Enable pubsub subscription permissions on the service account
```
gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID --member serviceAccount:my-dev-ac@${DEVSHELL_PROJECT_ID}.iam.gserviceaccount.com --role roles/pubsub.subscriber
gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID --member serviceAccount:my-dev-ac@{DEVSHELL_PROJECT_ID}.iam.gserviceaccount.com --role r.iam.gserviceaccount.com --role roles/pubsub.viewer
```
2. Define the application's kubernetes configuration file
```
 apiVersion: apps/v1
 kind: Deployment
 metadata:
   name: pubsub
 spec:
   selector:
     matchLabels:
       app: pubsub
   template:
     metadata:
       labels:
         app: pubsub
     spec:
       volumes:
       - name: google-cloud-key
         secret:
           secretName: my-dev-ac
       containers:
       - name: subscriber
         image: gcr.io/google-samples/pubsub-sample:v1
         volumeMounts:
         - name: google-cloud-key
           mountPath: /var/secrets/google
         env:
         - name: GOOGLE_APPLICATION_CREDENTIALS
           value: /var/secrets/google/my-dev-ac.json
```
Note:
* spec.template.spec.volumes.secret.secretName and spec.template.spec.volumes.containers.env.value refers to the secret captured from `kubectl get secrets my-dev-ac -o=json`

### Create NodeJS API on GKE
1. Download NodeJS src
```
git clone https://github.com/dennisholee/mob_api_poc.git ~/
```
2. Create Dockefile
```
FROM node:8

# Create app directory
WORKDIR /tmp/app

# Install app dependencies
# A wildcard is used to ensure both package.json AND package-lock.json are copied
# where available (npm@5+)
COPY package*.json ./

RUN npm install
# If you are building your code for production
# RUN npm install --only=production

# Bundle app source
COPY . .

EXPOSE 8080
CMD [ "npm", "start" ]
```
3. Build docker image
```
docker build -t mob-api .
```
4. (Optional) Login to private google repository
```
gcloud auth configure-docker 
```
5. Tag and push docker image for push to registry
```
docker tag mob-api gcr.io/mob-api:v1
docker push gcr.io/mob-api:v1
```
6. Setup and deploy docker image to kubernetes cluster
```
gcloud container clusters create kcluster --zone asia-east2-a --machine-type f1-micro --num-nodes 3
gcloud container clusters get-credentials kcluster --zone asia-east2-a
kubectl run mob-api --image gcr.io/mob-api:v1
```
7. Expose services to public internet
```
gcloud expose deployment mob-api --type LoadBalancer --port 80 --target-port 3000
```

<---------- to be updated ------------>
NodeJS publish message
1. Create service account
```
gcloud iam service-accounts create sv-my-dev --display-name sv-my-dev
export GOOGLE_APPLICATION_CREDENTIALS=$(PWD)/sv-my-dev.json
gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID --member serviceAccount:sv-my-dev@${DEVSHELL_PROJECT_ID}.iam.gserviceaccount.com --role roles/pubsub.viewer
```
1. Create topic and subscription 
```
gcloud pubsub subscriptions create my-subscription
gcloud pubsub subscriptions create my-subscription --topic my-topic
gcloud alpha pubsub subscriptions update my-subscription --push-endpoint https://my-subscription.${DEVSHELL_PROJECT_ID}.appspot.com/endpoint
```
<------------------------------------>






Error

 ERROR: (gcloud.container.clusters.create) ResponseError: code=403, message=

        (1) insufficient regional quota to satisfy request: resource "CPUS": request requires '9.0' and is short '1.0'. project has a quota of '8.0' with '8.0' av
ailable
Check whether "region" flag is used as this may mean multiple zone replication and cause quota issue:


Docker Management
Register auth

gcloud auth configure-docker


# Compute Engine

* Enabling IP forwarding for instances `--can-ip-forward`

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

### Change machine type
1. Stop instance `gcloud compute instances stop {INSTANCE_NAME} --zone {ZONE}`
2. Set machine type `cloud compute instance set-machine-type {INSTANCE_NAME} --zone {ZONE} --machine-type {MACHINE_TYPE}`
3. Start instance `gcloud compute instances start {INSTANCE_NAME} --zone {ZONE}`

### Create Image Snapshot of Persistence disk
1. _(Optional)_ Stop instance `gcloud compute instances stop {instance name} --zone {zone}`
Note:
List instances `gcloud compute instances list`

2. List instance images `gcloud compute disk list`

3. gcloud compute disks snapshot {instance_name} --snapshot-name {snapshot_name} --zone {zone}

### Restore snapshot to an existing compute instance in another zone
1. Stop compute instance `gcloud compute instances stop {instance name} --zone {zone}`
2. Create disk from snapshot `gcloud compute disk create {disk_name} --zone {target compute instance zone} --source-snapshot {snapshot-name}`
3. Detach existing disk `gcloud compute instances detach-disk {instance_name} --disk {disk_name} --zone {zone}`
   Note: disk section is missing when running `gcloud compute instances describe {instance_name}`
4. Attach new disk `gcloud beta compute instances attach-disk {instance_name} --zone {zone} --disk {disk_name}`

### Attach new persistence disk
1. Create disk `gcloud compute disks create {disk_name} --type pd-standard --zone {zone}`
2. Attach disk `gcloud compute instances attach-disk {instance_name} --zone {zone} --disk {disk_name}`
3. Check disk attached `gcloud compute instances describe --zone {zone}` At least two disk should be listed.

The following should be carried out on the instance prompt:
```
# List the device
sudo lsblk

# Format the device
sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/[DEVICE_ID]

```
For details on registering the device to file system table: [https://cloud.google.com/compute/docs/disks/add-persistent-disk#formatting](https://cloud.google.com/compute/docs/disks/add-persistent-disk#formatting)

### Create instance from another project's snapshot
1. (Optional) Create snapshot in source project if one does not exists `gcloud compute instances snapshot {instance_name} --zone {zone} --snapshot-name {snapshot_name}`
2. List the snapshot URI `gcloud compute snapshots list --uri`

Carry out the following in the target project console ...

3. Create disk from snapshot `gcloud compute disks create {disk_name} --source-snapshot {source_disk_uri}`
4. Create instance `gcloud compute instances create {instance_name} --zone {zone} --machine-type f1-micro --disk name={disk_name},boot=yes`

## Group templates and Managed Instances

### Create group template
```
gcloud compute instance-templates create {template_name} --machine-type {machine_type}
```

### Delete group template
```
gcloud compute instance-templates delete {template_name}
```

### Create managed group
```
gcloud compute instance-groups managed create {group_name} --zone {zone} --template {instance_template_name} --size {instance_count}
```

### Delete managed group
```
gcloud compute instance-groups list
gcloud compute instance-groups managed {group_name}
```
### Create managed group of Ngnix instances
Prepare the Ngnix image
1. Create instance 
```
gcloud compute instances create ngnix-img-instance --zone asia-east2-a --machine-type f1-micro --tags http-server
```
2. Install ngnix in new instance
```
gcloud compute ssh ngnix-img-instance
sudo apt-get update
sudo apt-get install nginx -y
sudo service nginx status
```
2. Create snapshot of disk
```
gcloud compute disks list
gcloud compute disks snapshot ngnix-img-snapshot --snapshot-names ngnix-img-snapshot
```
3. Create image from snapshot
```
gcloud compute images create ngnix-img --source-snapshot ngnix-img-snapshot
```
4. Create instance template
```
gcloud compute instance-templates create ngnix-tmpl --machine-type f1-micro --image ngnix-img-snapshot --tags http-server
```
5. Create instance group from template
```
gcloud compute instance-groups create ngnix-mgt-grp --zone asia-east2-a --template ngnix-tmpl --size 2
```

Create load balancing on the ngnix instances

6. Create health check to associate to backend service
```
gcloud compute health-checks create http ngnix-grp-healthcheck
```
7. Create backend service
```
gcloud compute backend-services create ngnix-bk-srv --health-check ngnix-grp-healthcheck --global
```
8. Add instance group to backend service
```
gcloud compute backend-services add-backend ngnix-bk-srv --global --instance-group ngnix-mgt-grp --instance-group-zone asia-east2-a
```
9. Create URL map the backend service
```
gcloud compute map-urls create ngnix-map-url --default-service ngnix-bk-srv
```
10. Register proxy to direct traffic to map-urls
```
gcloud compute target-http-proxies create ngnix-proxy --url-map ngnix-map-url
```
11. Register public IP address for the load balancer
```
gcloud compute addresses create ngnix-lb --global
```
12. Create forwarding rule from public IP address to proxy
```
gcloud compute forwarding-rule create ngnix-fwd-rule --global --address ngnix-lb --target-http-proxy ngnix-proxy --port 80
```

### Perform rolling patch on instance-group
1. Create instance template
```
gcloud compute instance-template create my-template-1 --machine-type f1-micro --image ubuntu-minimal-1604-xenial-v20181203 --image-project ubuntu-os-cloud
```
2. Create instance group
```
gcloud compute instance-groups managed create my-instance-template --zone asia-east2-a --template my-template-1 --size 3
```

3. Create new instance template
```
gcloud compute instance-template create my-template-2 --machine-type g1-small --image ubuntu-minimal-1604-xenial-v20181203 --image-project ubuntu-os-cloud
```

4. Perform rolling patch
```
gcloud beta compute instance-groups managed rolling-action start-update my-instance-group --zone asia-east2-a --version template=my-template-2
```

### Setup NodeJS API on compute engine
1. Create compute instance
```
gcloud compute instances create instance --zone asia-east2-a --machine-type f1-micro
```
2. SSH to new instance
```
gcloud compute ssh instance --zone asia-east2-a
```
3. Install NodeJS (Follow instructions from [https://github.com/nodesource/distributions/blob/master/README.md](https://github.com/nodesource/distributions/blob/master/README.md)
```
curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -
sudo apt-get install -y nodejs

# Using Debian, as root
curl -sL https://deb.nodesource.com/setup_11.x | bash -
apt-get install -y nodejs
```
4. Install git cli
```
sudo apt-get install git -y
```
5. Download api git repo
```
git clone https://github.com/dennisholee/mob_api_poc.git ~/mob_api_poc
```
6. Install dependencies
```
cd ~/mob_api_poc
npm install
npm start
```
Note: If the "error 404 Not Found: flatmap-stream@0.1.1" occurs then update the nodemon  
```
npm uninstall nodemon
npm i -D nodemon
```
7. Add firewall rule
```
gcloud compute firewall-rules create nodejs-rule --allow tcp:3000 --target-tags nodejs-rule
gcloud compute instances add-tags instances --zone asia-east2-a --tags nodejs-rule
```

### Update template on existing managed instance group
1. (Optional) Create the updated template if one does not exists
2. List available instance template `gcloud compute instance-templates list`
3. Update instance group configuration to use new template
```
gcloud compute instance-groups managed set-instance-template ngnix-mgt-grp  --zone asia-east2-a --template ngnix-tmpl-new
```
4. Perform rolling update
```
gcloud beta compute instance-groups managed rolling-action start-update ngnix-mgt-grp --zone asia-east2-a --version='template=ngnix-tmpl-new'
```

# Firewall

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

**Google shell configuration (gcloud)**
```
gcloud config set compute/zone asia-east-2a # Set the default zone
```

# Google Storage

## Cloud Storage
**Make bucket**
`gsutil mb -l {location} -p {project ID} gs://{global unique name}`

Location: https://cloud.google.com/storage/docs/bucket-locations

**List storage (buckets)**
```
gsutil ls -p project_id -l
gsutil ls gs://
```

**Describe bucket** `gsutil ls -L -b gs://{bucket_name}`

**Remove bucket** `gsutil rm -r gs://{bucket_name}`

### Encryption
You can only set customer-supplied encryption keys on individual objects. You cannot set a default customer-supplied encryption key for a bucket. [https://cloud.google.com/storage/docs/encryption/customer-supplied-keys](https://cloud.google.com/storage/docs/encryption/customer-supplied-keys)

**Encrypt bucket with customer managed encryption key**
Create key in KMS
1. Create keyring `gcloud kms keyrings create my-keyring --location asia-east2`
2. Create encryption key `gcloud kms keys create gcs-secret --location asia-east2 --keyring my-keyring --purpose encryption`
3. Set gcloud storage default key `gsutil kms encryption -k {key_path} gs://{bucket_name}`
 
**Encrypt object with customer supplied encryption key**
1. Generate AES key if there isn't one
```
git clone https://github.com/dennisholee/common-utils.git
cd common-utils
npm run genEncKey
```
2. Create boto config file "my-boto.cfg" as follows
```
[GSUtil]
encryption_key={AES key}
```
3. Upload object using the new key
```
BOTO_PATH={my-boto.cfg} gsutil cp {file} gs://{bucket}
```

### Create bucket with access control
1. Create role "my_project_dev"
```
gcloud iam roles create my_project_dev --project $DEVSHELL_PROJECT_ID
gcloud iam roles list --project $DEVSHELL_PROJECT_ID
```
2. Add user to role
```
gcloud projects add-iam-policy-binding  $DEVSHELL_PROJECT_ID --member user:{user_email} --role projects/$DEVSHELL_PROJECT_ID/roles/my_project_dev
gcloud projects get-iam-policy $DEVSHELL_PROJECT_ID
```
3. Grant bucket view access to role
```
gcloud iam roles update my_project_dev --project $DEVSHELL_PROJECT_ID --add-permissions storage.buckets.list,storage.objects.get
```
4. Create bucket
```
gsutil mb -l asia-east2 gs://$DEVSHELL_PROJECT_ID
```
5. Upload document and try to fetch artifact
```
gsutil cp {document_path} gs://$DEVSHELL_PROJECT_ID
```
Fetch document: https://console.cloud.google.com/storage/{PROJECT_ID}

### Enable Cloud Storage logging
1. Create the primary and its corresponding log buckets
```
gsutil mb -l asia-east2 gs://${DEVSHELL_PROJECT_ID}
gsutil mb -l asia-east2 gs://${DEVSHELL_PROJECT_ID}_log
gsutil list
```
2. Enable log updates to the log bucket
```
gsutil acl ch -g cloud-storage-analytics@google.com:W gs://${DEVSHELL_PROJECT_ID}_log
```
3. Set the private access to the log bucket
```
gsutil defacl set project-private gs://${DEVSHELL_PROJECT_ID}_log
```
4. Turn on logging
```
gsutil logging set on -b gs://${DEVSHELL_PROJECT_ID}_log gs://${DEVSHELL_PROJECT_ID}
gsutil ls -L -b gs://${DEVSHELL_PROJECT_ID} # Note "Logging configuration: Present"
```

### List cloud storage files using NodeJS
1. Create compute instance
```
gcloud compute instances create my-instance --zone asia-east2-a --machine-type f1-micro
```
2. Add firewall rule
```
gcloud compute firewall-rules create fw-node-app --allow tcp:3000 --target-tags fw-node-app
gcloud compute instances add-tags my-instance --zone asia-east2-a --tags=fw-node-app
```
3. Create service account for application to access cloud storage with appropriate permissions (note the permission should be more fine-grain)
```
gcloud iam service-accounts create sv-my-dev
gsutil iam ch serviceAccount:sv-my-ac@{DEVSHELL_PROJECT_ID}.iam.gserviceaccount.com:objectCreator,objectViewer gs://$DEVSHELL_PROJECT_ID
```
4. Create service account sv-my-dev's key for NodeJS
```
gcloud iam service-accounts keys create sv-my-dev.json --iam-account sv-my-ac@${DEVSHELL_PROJECT_ID}.iam.gserviceaccount.com
```
5. Login to "my-instance"
```
gcloud compute ssh my-instance --zone asia-east2-a
```
6. Via GCP cloud shell upload the file "sv-my-dev.json" to compute engine "my-instance"

The following to be executed on compute engine.

7. Define the environment variable to indicate the location of the service account credential
```
export GOOGLE_APPLICATION_CREDENTIALS=$(pwd)/sv-my-dev.json
```
8. Prep the compute engine and setup the application
```
sudo apt-get update -y
curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install git -y
git clone https://github.com/dennisholee/my-gcp-gcs.git
```
9. Clone the "env/template.properties" to "env/development.properties" and update the bucket name
```
[main]
app.port=3000

[gcp]
gcs.url=https://console.cloud.google.com/storage/
gcs.bucketName={BUCKET_NAME}
```
10. Install the application dependencies and start
```
npm install
npm run dev=development
```

Error case:
```
CommandException: "logging set on" command spanning providers not allowed.
```
Make sure the logging bucket exists and defined in the CLI argument.

## Cloud SQL
![](https://github.com/dennisholee/notes/blob/master/Choosing%20Cloud%20SQL.png)

To enable Cloud SQL API `gcloud services enable sqladmin.googleapis.com`

### Create SQL instance
```
gcloud sql instances create my-instance --tier db-f1-micro --region east-asia2
gcloud sql instances create my-instance --tier db-f1-micro --region east-asia2 --databases-version POSTGRES_9_6
```

### Create Database in instance
`
gcloud sql database create my-database --instance my-instance
`

### Update Database root password
`
gcloud sql users set-password root --host=% --instance={INSTANCE_NAME} --prompt-for-password
`

### Export Database
[https://cloud.google.com/sql/docs/mysql/import-export/creating-sqldump-csv#std](https://cloud.google.com/sql/docs/mysql/import-export/creating-sqldump-csv#std)
```bash
mysqldump 
--databases [DATABASE_NAME] \
-h [INSTANCE_IP] \
-u [USERNAME] -p \
--hex-blob \ # Export binary
--skip-triggers \ # Ignore trigger
--single-transaction 
--set-gtid-purged=OFF \ # Global transaction ID 
--ignore-table [VIEW_NAME1] [...] \
--default-character-set=utf8mb4 > [SQL_FILE].sql
```

[https://www.slideshare.net/MyDBOPS/mysql-gtid-concepts-implementation-and-troubleshooting](https://www.slideshare.net/MyDBOPS/mysql-gtid-concepts-implementation-and-troubleshooting)

Global Transaction Identifier (GTID) is a unique identified created for each transaction committed on the server. This identifier is unique not only to the server on which it originated but is unique across all servers in a given replication cluster.

GTID = Server_uuid:transaction_id



### Import SQL Files to Cloud SQL
```
# Create bucket and update SQL file
gsutil mb gs://${DEVSHELL_PROJECT_ID}
gsutil cp {SQL_FILE} gs://${DEVSHELL_PROJECT_ID}

# Create instance if not available
gcloud sql instances create {INSTANCE_NAME}

# Import SQL file
gcloud sql import sql {INSTANCE_NAME} gs://${DEVSHELL_PROJECT_ID}/${SQL_FILE}
```

ERROR: (gcloud.sql.import.csv) HTTPError 403: The service account does not have the required permissions for the bucket.

[https://cloud.google.com/sql/docs/mysql/import-export/importing](https://cloud.google.com/sql/docs/mysql/import-export/importing)
```
# Update permissions ...
export sqluser=`gcloud sql instances describe rentals --format="value(serviceAccountEmailAddress)"`
gsutil acl ch -u $sqluser:W gs://${DEVSHELL_PROJECT_ID}
gsutil acl ch -u $sqluser:R gs://${DEVSHELL_PROJECT_ID}/{IMPORT_FILE}

# Import files ... (refer to above)

# Delete permissions ...
gsutil acl ch -d $sqluser gs://${DEVSHELL_PROJECT_ID}/{IMPORT_FILE}
gsutil acl ch -d $sqluser gs://${DEVSHELL_PROJECT_ID}
```

### Connect to database
`
gcloud sql connect myinstances --user=root --quiet
`

### Connect from Compute Engine to Cloud SQL instance
[https://cloud.google.com/sql/docs/mysql/sql-proxy](https://cloud.google.com/sql/docs/mysql/sql-proxy)

1. Create compute instance with "sqlservice.admin" scope
```
gcloud compute instances create gce-db --zone asia-east2-b --machine-type f1-micro --scopes https://www.googleapis.com/auth/sqlservice.admin
```
2. Get the Cloud SQL connection name (connectionName) for later setup
```
gcloud sql instances describe my-instance --format "value(connectionName)"
```
3. Login to remote instance
```
gcloud compute ssh gce-db --zone asia-east2-b
```

Execute the following on compute engine:

4. Patch and install the instance
```
sudo apt-get update
sudo apt-get install mysql-client -y
```

5. Deploy the Cloud SQL proxy
```
wget https://dl.google.com/cloudsql/cloud_sql_proxy.linux.amd64 -O cloud_sql_proxy
chmod +x cloud_sql_proxy
```
6. Start the Cloud SQL proxy
```
./cloud_sql_proxy -instances={connectionName}=tcp:3306 &
```

7. Connect to the Cloud SQL proxy via MySQL client (note client will connect to the proxy)
```
mysql -u root -p -h 127.0.0.1
```

Read Replicas:
```shell
gcloud sql instances describe {instance}
gcloud sql instances patch --enable-bin-log {instance}
gcloud sql instances create {instance}-replica-0 --master-instance-name={instance}
```

Failover Replicas:

External Replicas:

External Masters:

### Requirements for point-in-time recovery

[https://cloud.google.com/sql/docs/mysql/backup-recovery/restore](https://cloud.google.com/sql/docs/mysql/backup-recovery/restore)

> To perform a point-in-time recovery, your source instance must have Automate backups and 
> Enable binary logging selected. In addition, your instance must have a backup that was taken 
> before the event you want to recover from, as well as continuous binary logs from the time that backup was taken.

### PostgresSQL

#### Create instane
```shell
gcloud sql instances create myinstance --database-version POSTGRES_9_6 --zone asia-east2-a --cpu=2 --memory=7680MiB
```

### External Application Connectivity

Register application's IP address in the authorized networks.
![https://github.com/dennisholee/notes/blob/master/External%20APP%20Cloud%20SQL.png](https://github.com/dennisholee/notes/blob/master/External%20APP%20Cloud%20SQL.png)



## Cloud DataStore

### Managing indexes
1. Create YAML file (refer to [https://cloud.google.com/appengine/docs/standard/python/config/indexref](https://cloud.google.com/appengine/docs/standard/python/config/indexref))
```
indexes:

- Kind: Car
  ancestor: none
  properties:
  - name: door
    direction: asc
  - name: yearOfLaunch
    direction: desc
```
2. Create index in gcloud
`
gcloud datastore indexes create index.yaml
`

# Data Storage Matrix

|              | Cloud Storage | Cloud SQL | Spanner | Datastore | BigTable | BigQuery |
|--------------|---------------|-----------|---------|-----------|----------|----------|
| Backup       |               | Scheduled Job or on Demand | Avro or CSV to Cloud Storage | Self managed via scripts and schedule job | Google Cloud Dataproc | |
| Transfer     | GSUtil for on prem. Storage Transfer Service for online. | Dataflow | 
| 

# IAM 
![](https://github.com/dennisholee/notes/blob/master/sa-flowchart.png)

[https://cloud.google.com/iam/docs/understanding-roles](https://cloud.google.com/iam/docs/understanding-roles)
Role types
There are three types of roles in Cloud IAM:
* Primitive roles, which include the Owner, Editor, and Viewer roles that existed prior to the introduction of Cloud IAM
* Predefined roles, which provide granular access for a specific service and are managed by GCP
* Custom roles, which provide granular access according to a user-specified list of permissions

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

## Private VPC
* No public IP address assigned
```shell
gcloud compute networks create {network_name} --subnet-mode=custom
```

### Private Google Access
* Enables VM instances with only internal (private) IP addresses (no external IP addresses) to reach the public IP addresses of Google APIs and services.
```shell
gcloud compute networks subnets create privatesubnet --network {network_name} --region us-central1 --range 10.0.0.0/24 --enable-private-ip-google-access --help
```

## VPC Service Controls

* VPC Service Controls improves your ability to mitigate the risk of data exfiltration from Google-managed services like Cloud Storage and BigQuery.

## Create a new VPC network

### Subnet mode : Auto
```console
# Create network
gcloud compute networks create foonet --subnet-mode auto
# Enable SSH to VPC
gcloud compute firewall-rules create foonet-ssh --action allow --direction ingress --rules tcp:22 --network foonet
```

### Subnet mode : custom
```
gcloud compute networks create foonet --subnet-mode custom
gcloud compute networks subnets create foonet-subnet-asia --network foonet --region asia-east2 --range 10.130.0.0/20 
gcloud compute networks subnets list --filter '(foonet)'

# Create VM in subnet
gcloud compute instances create foo-vm --network foonet --subnet foonet-subnet-asia --machine-type n1-standard-1 --zone asia-east2-a
```
gcloud compute firewall-rules create <FIREWALL_NAME> --network management --allow tcp:22,tcp:3389,icmp

## VPC Peering

```console
# Create 1st leg
gcloud compute networks peerings create peering-1-2 --network mynetwork --peer-network privatenet

# Create 2nd leg
gcloud compute networks peerings create peering-2-1 --network privatenet --peer-network mynetwork --auto-create-routes

# List network peerings
gcloud compute networks peerings list

# List routes
gcloud compute routes list --filter '(peering)'
gcloud compute routes list --filter '(peering-2-3)'
gcloud compute routes list --filter '(peering-2-1)'

# List subnets
gcloud compute networks subnets list --filter '(privatenet)'
gcloud compute networks subnets list --filter '(mynetwork)'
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

# PubSub

## Create Topic
`gcloud pubsub topic create my-topic`

# Low Latency
## Options
* Single region deployment
* Cloud CDN delivery 
* Cloud load balancing such that SSL terminates at the edge

# Auditing

## Cloud Audit Logs
1. Admin activity logs
   * Turned on and cannot be modified
   * Logs config and metadata operations
2. Data access logs
   * Turned off (except for BigQuery) - Update "Audit Logs" is "IAM & Admin"
   * Data read / write operations


# High Availability

# Purge Environment Resources

## Delete all disks
```
while read a; do gcloud compute disks delete $a --quiet; done <<<`gcloud compute disks list --uri | tail --lines
=+2`                                              
```
# Error Code
## Quota errors
If your project exceeds a particular quota while using a service, the platform will return an error.

In general, GCP will return a HTTP 429 error code if you're using HTTP/REST to access the service, or ResourceExhausted if you're using gRPC. How this error appears to you is service-dependent.
[https://cloud.google.com/docs/quota#quota_errors](https://cloud.google.com/docs/quota#quota_errors)

If your app exceeds the free quota for a resource needed to initiate a request, such as the bandwidth quota or instance hours quota, users of the app will get a server error, such as a HTTP 503 error
[https://cloud.google.com/appengine/pricing](https://cloud.google.com/appengine/pricing)

# Cloud DevSecOps
[https://docs.microsoft.com/en-us/azure/devops/articles/security-validation-cicd-pipeline?view=vsts](https://docs.microsoft.com/en-us/azure/devops/articles/security-validation-cicd-pipeline?view=vsts)

[https://forsetisecurity.org/about/](https://forsetisecurity.org/about/)