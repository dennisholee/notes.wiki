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

```sh
create UserSelfService --realm SMEP --body "{ \"generalConfig\" : {  \"signingSecretKeyAlias\" : \"selfservicesigntest\", \"encryptionKeyPairAlias\" : \"selfserviceenctest\"  }, \"userRegistration\" : { \"userRegistrationEnabled\" : true, \"userRegisteredDestination\" : \"default\", \"userRegistrationEmailVerificationEnabled\" : false } }"
```

<details>
  <summary>Output</summary>

```
===> {
    "generalConfig": {
        "encryptionKeyPairAlias": "selfserviceenctest",
        "signingSecretKeyAlias": "selfservicesigntest",
        "captchaVerificationUrl": "https://www.google.com/recaptcha/api/siteverify",
        "kbaQuestions": [
            "4|en|What is your mother's maiden name?",
            "3|en|What was the name of your childhood pet?",
            "2|en|What was the model of your first car?",
            "1|en|What is the name of your favourite restaurant?"
        ],
        "minimumAnswersToDefine": 1,
        "minimumAnswersToVerify": 1,
        "validQueryAttributes": [
            "uid",
            "mail",
            "givenName",
            "sn"
        ]
    },
    "userRegistration": {
        "userRegistrationEnabled": true,
        "userRegistrationCaptchaEnabled": false,
        "userRegistrationEmailVerificationEnabled": false,
        "userRegistrationEmailVerificationFirstEnabled": false,
        "userRegistrationKbaEnabled": false,
        "userRegistrationTokenTTL": 300,
        "userRegistrationEmailSubject": [
            "en|Registration email"
        ],
        "userRegistrationEmailBody": [
            "en|<h2>Click on this <a href=\"%link%\">link</a> to register.</h2>"
        ],
        "userRegistrationValidUserAttributes": [
            "userPassword",
            "mail",
            "kbaInfo",
            "givenName",
            "inetUserStatus",
            "sn",
            "username"
        ],
        "userRegisteredDestination": "default"
    },
    "forgottenPassword": {
        "forgottenPasswordEnabled": false,
        "forgottenPasswordCaptchaEnabled": false,
        "forgottenPasswordEmailVerificationEnabled": true,
        "forgottenPasswordKbaEnabled": false,
        "numberOfAttemptsEnforced": false,
        "numberOfAllowedAttempts": 1,
        "forgottenPasswordTokenTTL": 300,
        "forgottenPasswordEmailSubject": [
            "en|Forgotten password email"
        ],
        "forgottenPasswordEmailBody": [
            "en|<h2>Click on this <a href=\"%link%\">link</a> to reset your password.</h2>"
        ]
    },
    "forgottenUsername": {
        "forgottenUsernameEnabled": false,
        "forgottenUsernameCaptchaEnabled": false,
        "forgottenUsernameKbaEnabled": false,
        "forgottenUsernameEmailUsernameEnabled": true,
        "forgottenUsernameShowUsernameEnabled": false,
        "forgottenUsernameTokenTTL": 300,
        "forgottenUsernameEmailSubject": [
            "en|Forgotten username email"
        ],
        "forgottenUsernameEmailBody": [
            "en|<h2>Your username is <span style=\"color:blue\">%username%</span>.</h2>"
        ]
    },
    "profileManagement": {
        "profileProtectedUserAttributes": [
            
        ]
    },
    "advancedConfig": {
        "userRegistrationConfirmationUrl": "http://openam.internal:8080/AM-6.5.2/XUI/?realm=${realm}#register/",
        "forgottenPasswordConfirmationUrl": "http://openam.internal:8080/AM-6.5.2/XUI/?realm=${realm}#passwordReset/",
        "userRegistrationServiceConfigClass": "org.forgerock.openam.selfservice.config.flows.UserRegistrationConfigProvider",
        "forgottenPasswordServiceConfigClass": "org.forgerock.openam.selfservice.config.flows.ForgottenPasswordConfigProvider",
        "forgottenUsernameServiceConfigClass": "org.forgerock.openam.selfservice.config.flows.ForgottenUsernameConfigProvider"
    },
    "_rev": "-787143084",
    "_type": {
        "_id": "selfService",
        "name": "User Self-Service",
        "collection": false
    },
    "_id": ""
}
```
</details>

### Register new user

```sh
curl \
--header "Accept-API-Version: resource=1.0, protocol=1.0" \
http://openam.internal:8080/AM-6.5.2/json/realms/SMEP/selfservice/userRegistration
```

<details>
  <summary>Output</summary>

```
{"type":"userDetails","tag":"initial","requirements":{"$schema":"http://json-schema.org/draft-04/schema#","description":"New user details","type":"object","required":["user"],"properties":{"user":{"description":"User details","type":"object"}}}}
```
</details>


```sh
curl \
--header "Accept-API-Version: resource=1.0, protocol=1.0" \
--request POST \
--header "Content-Type: application/json" \
--data \
'{
    "input": {
       "user": {
         "username": "dennislee",
         "givenName": "Dennis Lee",
         "sn": "User",
         "mail":"dennislee@example.com",
         "userPassword": "forgerock",
         "inetUserStatus": "Active"
       }
    }
}' \
http://openam.internal:8080/AM-6.5.2/json/realms/SMEP/selfservice/userRegistration?_action=submitRequirements
```

<details>
  <summary>Output</summary>

```
{"type":"activityAuditStage","tag":"end","status":{"success":true},"additions":{}}
```
</details>

# Useful Links
* https://backstage.forgerock.com/docs/amster/6.5/entity-reference/
* https://www.jsonschemavalidator.net/