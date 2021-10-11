# VPC

### VPC Endpoints
1. Gateway Endpoints - S3, DynamoDB
2. Interface Endpoints - PrivateLink

# Storage

|Storate Type|On-Premise|Protocol|AWS|
|-|-|-|-|
|Block Storage|SAN, Disk||Elastic Block Storage|
|File Storage|NAS|NFS, SMB|Elastic File Storage (NFS), FSx Storage (SMB - Server Message Block)|
|Object Storage||REST|S3|

|Media|Description|Single AZ|Multiple AZ|Single Region|Multiple Region|
|-|-|-|-|-|-|
|Elastic Block Store (EBS)|
|Elastic File System (EFS)|Similar to NAS|Y|Y|Y|N|
|FSx|Windows shared file system|

Storage Gateway
* On-premise to AWS