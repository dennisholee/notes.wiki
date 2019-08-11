Following exercise was conducted on Google Cloud Platform


| Software | Version |
|----------|---------|
| OpenAM   | 6.5.2   |
| Tomcat   | 9.0.22  |
| Amster   | 6.5.2   |

# Environment Setup
```terraform
resource "google_compute_instance" "bastion" {
  name = "bastion-host"
  zone = "europe-west2-a"
  machine_type = "n1-standard-1"

  tags = ["fw-bastion"]

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-9"
    }
  }

  network_interface {
    subnetwork = "${var.my-vpc-dmz}"
    access_config {

    }
  }

  metadata_startup_script = "sudo apt-get update; sudo apt-get -y install unzip openjdk-11-jdk; wget http://apache.01link.hk/tomcat/tomcat-9/v9.0.22/bin/apache-tomcat-9.0.22.tar.gz; tar xzf apache-tomcat-9.0.22.tar.gz; sudo mv apache-tomcat-9.0.22 /usr/local/apache-tomcat9; echo 'export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64' >> ~/.bashrc; echo 'export CATALINA_HOME=/usr/local/apache-tomcat9' >> ~/.bashrc;echo export JAVA_OPT=${JAVA_OPT} -Xms 2048m -Xmx 2048m > /usr/local/apache-tomcat9/bin/setenv.sh;"
  service_account {
    scopes = ["cloud-platform"]
  }
}

```

# OpenAM Installation
```sh
./amster
```

```
install-openam --serverUrl http://openam.local:8080/AM-6.5.2 --adminPwd password --acceptLicense

connect -i http://openam.local:8080/AM-6.5.2
```

# Configuration

## Create Realm
```sh
create Realms --global --body "{ \"name\" : \"SMEP\", \"active\" : true, \"parentPath\" : \"\/\", \"aliases\" : [\"smep.local\"]  }"
```

To verify
```sh
query Realms --global
```

<details>
  <summary>Output</summary>

```
===> [
    {
        "name": "/",
        "active": true,
        "aliases": [
            "openam",
            "openam.internal"
        ],
        "_rev": "1848604971",
        "_id": "Lw"
    },
    {
        "name": "SMEP",
        "active": true,
        "parentPath": "/",
        "aliases": [
            "smep.local"
        ],
        "_rev": "1128333176",
        "_id": "L1NNRVA"
    }
]
```
</details>

## User Self Service

[https://backstage.forgerock.com/docs/amster/6.5/entity-reference/#sec-amster-entity-userselfservice](https://backstage.forgerock.com/docs/amster/6.5/entity-reference/#sec-amster-entity-userselfservice)

# Useful Links
* https://backstage.forgerock.com/docs/amster/6.5/entity-reference/
* https://www.jsonschemavalidator.net/