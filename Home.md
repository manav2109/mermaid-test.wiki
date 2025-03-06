```mermaid
mindmap
  root[Containerise Application]
    id1["## Steps to Containerise Application"]:::clickable
      id2["### Create Dockerfiles"]:::clickable
      id3["### Build and Test Docker Images"]:::clickable
      id4["### Update CircleCI Pipeline"]:::clickable
    id5["## Set up initial Hako Application"]:::clickable
      id6["### Structure of Hako Manifest Configuration"]:::clickable
      id7["### Create Application Manifests"]:::clickable
    id8["## Set up registry credentials for Cloudsmith"]:::clickable
    id9["## Configure Secrets"]:::clickable
    id10["## Configure Splunk Logging"]:::clickable
    id11["## Configure IAM Policy"]:::clickable
    id12["## Update Deployment Pipeline"]:::clickable
    id13["## Test and Validate"]:::clickable
    id14["## Add Ops Monitoring"]:::clickable
      id15["### Setup Pingdom Checks"]:::clickable
      id16["### Setup Heimdall Checks"]:::clickable
    id17["## Update Biz-Ops"]:::clickable
    id18["## Switch Traffic Over"]:::clickable
      id19["### Fastly Configuration"]:::clickable
      id20["### Route53 DNS Routing"]:::clickable

classDef clickable fill:#f9f,stroke:#333,stroke-width:2px;
```

## Containerise Application

###      **Steps to Containerise Application**

1. **Create Dockerfiles for the application** (if not already existing).

   ### **Dockerfile Example : [Dockerfile](https://github.com/Financial-Times/cat-hq/blob/main/Dockerfile)**

```
# syntax=docker/dockerfile:1
# Use an official Node.js runtime as a parent image
FROM node:22-bookworm-slim

# Set environment variable NODE_ENV if provided, default to 'production'
ARG NODE_ENV=production
ENV NODE_ENV=$NODE_ENV

# Expose the port the server runs on
EXPOSE 3000

# Set to node user to avoid using root
USER node

# Set the working directory inside the container
WORKDIR /app

# Copy package.json and package-lock.json, ensuring proper ownership for node user
COPY --chown=node:node package*.json ./

# npm clean install, skipping development dependencies
RUN --mount=type=secret,id=DOCKER_NPMRC,uid=1000,target=.npmrc \
     npm ci --omit=dev --ignore-scripts && npm cache clean --force

# Copy the rest of the application code, ensuring proper ownership
COPY --chown=node:node . .

# Set the default start command
CMD ["node", "app.js"]
```

### 

2. **Build and test Docker images locally and test**:

```
docker buildx build --tag hako-web-playbook:latest .
docker run -p 3000:3000 hako-web-playbook:latest
```

Go to [http://localhost:3000](http://localhost:3000) to test the newly dockerized application.

3. **Update CircleCI pipeline to Build and Push Docker images to Cloudsmith container registry.**

### **CircleCI Pipeline Example : [CircleCI-config.yaml](https://github.com/Financial-Times/cat-hq/blob/main/.circleci/config.yml)**

```
version: 2.1

orbs:
  docker: circleci/docker@2.8.2
  cloudsmith-oidc: ft-circleci-orbs/cloudsmith-oidc@1.0
  hako: ft-circleci-orbs/hako@1.0

workflows:
  container-lifecycle:
    jobs:
      - docker/hadolint:
          name: Lint Dockerfile
          dockerfiles: Dockerfile
          hadolint-tag: 2.12.0-debian
          
      - build_to_cloudsmith:
          name: Build Image
          requires:
            - Lint Dockerfile
          image_name: financial-times-internal-releases/$CIRCLE_PROJECT_REPONAME
          version: 0.1.<< pipeline.number >>

      - hako/deploy_image:
          context: circleci-oidc-empty-context
          name: Deploy to AWS (Test EU)
          requires:
            - Build Image
          filters:
            branches:
              only: main
          aws_account_id: "545009868717"
          aws_region: eu-west-1
          hako_env: test-eu-west-1
          hako_app: ${CIRCLE_PROJECT_REPONAME}
          image_tag: 0.1.<< pipeline.number >>
          image_name: ${CIRCLE_PROJECT_REPONAME}

...removed - refer to link...
```

### The circleCI new setup needs two Environment Variables to be added into the frontend of the circleCI project as below.

```
CLOUDSMITH\_ORGANISATION
CLOUDSMITH\_SERVICE\_ACCOUNT
```

### **Additional Notes**

* If the application does not have a Dockerfile, one must be created from scratch.  
* Ensure BuildKit is enabled for optimized image builds.  
* Cloudsmith registry is used to store and manage Docker images.  
* Automated deployment includes different environments (Test EU, Prod EU, Prod US).

## Set up initial Hako Application

### **1\. Structure of Hako Manifest Configuration**

Ensure your **Hako** configuration directory follows the required structure:

```
hako-config
├── apps
│   ├── <application-name>
│   │   ├── <environment-name>
│   │   │   └── app.yaml
│   │   └── ...
│   └── ...
└── environments
    ├── <environment-name>
    │   └── env.yaml
    └── ...
```

Note : Developers can opt to keep the application hako-config file alongside their application's codebase. Alternatively, it can be situated in a separate repository and managed independently of the application.

Example for **hako-web-playbook:**:

```
hako-config
├── apps
│   ├── hako-web-playbook
│   │   ├── prod-eu-west-1
│   │   │   └── app.yaml
│   │   ├── prod-us-east-1
│   │   │   └── app.yaml
│   │   └── test-eu-west-1
│   │       └── app.yaml
└── environments
    ├── prod-eu-west-1
    │   └── env.yaml
    ├── prod-us-east-1
    │   └── env.yaml
    └── test-eu-west-1
        └── env.yaml
```

### **2\. Create Application Manifests (`app.yaml`)**

For each environment, define the `app.yaml` file with the necessary parameters.

## Set up registry credentials for Cloudsmith

```
hako env registry-credential create -t <registry-type> -u <username>

# e.g.  hako env registry-credential create -t cloudsmith -u cloudenablement-read-only 
```

Use Cloudsmith service account credentials.

The credentials can be found in AWS Secrets Manager at `/hako/registry-credential/<registry-type>/<username>`.

Example `app.yaml` for **hako-web-playbook** in the **test-eu-west-1** environment:

```
---
application: hako-web-playbook
environment: test-eu-west-1

stacks:
  web:
    type: public-load-balanced-web-service
    parameters:
      TaskCount: 2                       # Number of ECS tasks (Heroku Dyno Equivalent)
      TaskCpu: 512                       # CPU Units (Heroku Dyno Performance)
      TaskCpuArchitecture: ARM64         # Choose ARM64 or X86_64
      TaskMemory: 1024                   # Memory in MB
      ContainerRegistry: docker.packages.ft.com/financial-times-internal-releases
      ContainerRegistryCredentialsSecretName: /hako/registry-credential/<registry-type>/<username>
      ContainerGoodToGoEndpoint: /__gtg   # Health check endpoint

  circleci-deployment-role:
    type: circleci-deployment-role
    parameters:
      CircleciProjectId: 1234-Your-Circle-CI-Project-UUID

tags:
  systemCode: hako-web-playbook
  environment: test-eu-west-1
```

**Note :** Docker images are built for both ARM64 and X86\_64 architectures. Using Graviton 2 with ARM64 architecture can reduce costs.

**Parameters Mapping from Heroku Dyno Types**:

| Heroku Dyno Type |           TaskCpu | TaskMemory | TaskCpuArchitecture |
| ----- | :---- | ----- | ----- |
| **Free/Basic** | 256 | 512 MB | X86\_64 |
| **Standard-1X** | 512 | 1024 MB | ARM64/X86\_64 |
| **Standard-2X** | 1024 | 2048 MB | ARM64/X86\_64 |
| **Performance-M** | 2048 | 4096 MB | ARM64/X86\_64 |
| **Performance-L** | 4096 | 8192 MB | ARM64/X86\_64 |

### **3\. Ensure [Good-to-Go](https://docs.google.com/document/d/11paOrAIl9eIOqUEERc9XMaaL3zouJDdkmb-gExYFnw0/edit?usp=drive_link) (`/__gtg`) Endpoint**

1. Confirm your application exposes a **`/__gtg`** endpoint to report the application's health.

Example for a **Node.js** application:

```javascript
const express = require('express');
const app = express();

app.get('/__gtg', (req, res) => res.sendStatus(200));

app.listen(8080, () => console.log('App running on port 8080));
```

2. Ensure the endpoint is properly reflected in the `ContainerGoodToGoEndpoint` parameter in `app.yaml`.

### 

### **5\. Create Environment Configuration (`env.yaml`)**

In the `environments` folder, define `env.yaml` for each environment.

Example `env.yaml` for **test-eu-west-1**:

```
---
type: environment
parameters:
  DopplerIntegrationUUID: <get this via >
  ParentHostedZoneId: Z04934643QG7WCR72IUVE
  ParentDomainName: blueprint-test.ftweb.tech
  EnvironmentSubdomain: eu-west-1
  VpcId: vpc-0bb9fb9632425d705
  PrivateSubnets:
    - subnet-0aaf30b7a88224c60
    - subnet-00935f9078f9c3b5c
    - subnet-0ac4cf553d88219f8
  PublicSubnets:
    - subnet-033cd73610f5d73f6
    - subnet-0ed72f3043be3cc8f
    - subnet-08321d796cc3987de
tags:
  systemCode: hako-web-playbook
  environment: d
```

### 

### **6\. Deploy the Application**

1. Create the Hako application:

```
$ hako app deploy -a hako-web-playbook -e test-eu-west-1

A new version of hako is available: 0.1.10-alpha. Please update, from 0.0.1-alpha.local!
AWS info: ft-tech-container-blueprint-test/545009868717 eu-west-1 AWSReservedSSO_FT-Engineer_dfa246f8cdcfb0aa/rakesh.malik.aws@ft.com

Checking pre-requisites ...
 - Environment 'test-eu-west-1' exists and is in 'UPDATE_COMPLETE' state.

Deploying app stacks ...
 - Creating app stack 'hako-web-playbook-test-eu-west-1-web' ...

.....removed....

App deployment took 1m 40s
Deployed app 'hako-web-playbook' successfully in environment 'test-eu-west-1'
```

2. Deploy the Docker image:

```
$ hako image deploy --app hako-web-playbook --env test-eu-west-1 --image-name nginx --image-tag latest
A new version of hako is available: 0.1.11-alpha. Please update, from 0.1.10-alpha!
AWS info: ft-tech-container-blueprint-test/545009868717 eu-west-1 AWSReservedSSO_FT-Engineer_dfa246f8cdcfb0aa/rakesh.malik.aws@ft.com

Checking stack ...
 - App stack 'hako-web-playbook-test-eu-west-1-web' exists
 - Stack is in 'CREATE_COMPLETE' state. Proceeding with deployment.

Checking if image exists ...
 - Image nginx:latest exists in the registry docker.packages.ft.com/financial-times-internal-releases.
 - Image 'nginx:latest' exists

Deploying image 'nginx:latest' to app 'hako-web-playbook' in environment 'test-eu-west-1' ...
 - Updating stack 'hako-web-playbook-test-eu-west-1-web' from image 'hako-service-default-image' to image 'nginx:latest' ...
 - Waiting for stack to update ...


```

## Configure Secrets

1. **Setup Doppler config sync from the application**  
   **Create secret in AWS Secrets Manager from Doppler config:**

```
$ doppler login
$ export DOPPLER_TOKEN=$(doppler configure get token --plain)
$ hako app secret-sync create -p hako-web-playbook -c test -e test-eu-west-1 -a hako-web-playbook
AWS info: ft-tech-container-blueprint-test/545009868717 eu-west-1 AWSReservedSSO_FT-Engineer_dfa246f8cdcfb0aa/rakesh.malik.aws@ft.com

Retrieving Doppler API key from env...
Creating sync...
Successfully created config sync '5cc45417-6efb-4e8b-bfa0-b142860d19d0' in Doppler for project 'hako-web-playbook' and config 'test' to AWS secrets manager secret '/hako/container-secrets/hako-web-playbook/test-eu-west-1/doppler'.
Successfully synchronised secret '/hako/container-secrets/hako-web-playbook/test-eu-west-1/doppler' from Doppler project 'hako-web-playbook' and config 'test' to AWS Secrets Manager for application 'hako-web-playbook' in environment 'test-eu-west-1'.
```

     
   Note: The project of secret have to exist in [doppler](https://dashboard.doppler.com/workplace/99fbb11f5bea112e94dd/projects) named after option \-p

   **List existing secret syncs:**

```
hako app secret-sync list
Project        	Config  Hako App    	Hako Env    	AWS Account   AWS Region  Status   Last Sync     	 
hako-web-playbook 	test	hako-web-playbook  test-eu-west-1  545009868717  eu-west-1   Enabled  2025-02-27 09:46:41
```

   #####     **Check Doppler integrations:** {#check-doppler-integrations:}

```
hako doppler list-integrations
Doppler Integration UUID          	Name                                      	Status  
fb9cfd53-708b-4a0c-bc33-0f2950522076  Accelerate AI Prod - 381492247211         	Enabled
faa17ec3-83d8-41a1-93fc-e86bf79ba629  AWS Composer Prod - 783072210281          	Enabled
4dcdc385-91d1-42e9-a148-d0fcc01bf638  AWS Composer Test - 822381380577          	Enabled
3f598772-8aa1-4fd3-a1ad-9247b8604bca  Community Prod (Legacy) - 387243903490    	Enabled
bf35d37e-5a01-46a9-bac0-79b7411e35ca  Container BluePrint Prod - 741448957635   	Enabled
32967c9a-f5c4-4907-beda-65ab0bc59aa6  Container BluePrint Test - 545009868717   	Enabled
469e537f-6bb6-45b4-a32f-526ad8274fed  Cyber Security Prod - 440758641509        	Enabled
1ca78307-53cb-4800-8f66-6d18224b6f7a  Data Prod - 416899846818                  	Enabled
64357499-1256-417d-8152-13c3dd31b6f5  Developer Sandbox - 810385116814          	Disabled
```

   This gives a list of integrations with UUID which can be used in env.yaml manifest.

   

   **Update the Hako application:**

```
hako app deploy -a hako-web-playbook -e test-eu-west-1
```

   **Verify secrets are available to the application**

    Go to doppler [site](https://dashboard.doppler.com/workplace/99fbb11f5bea112e94dd/projects/cat-hq/sync/aws_secrets_manager/manage) and check the sync

## Configure Splunk Logging

1. **Ensure `SPLUNK_HEC_TOKEN` is defined in Doppler application secrets.**  
2. **Verify the token has permission to push logs to the Hako index.**  
3. **Set `LogDestination: splunk` in the app manifest.**  
4. **Set `LogIndex` if required (default index is `hako`).**  
5. **Update the Hako application:**

```
hako app deploy -a hako-web-playbook -e test-eu-west-1
```

6. **Verify logs are appearing in [Splunk](https://financialtimes.splunkcloud.com/en-US/app/search/search) (default index \= `hako`).**  
 


   7. ## Configure Metrics – still WIP on Internal FT

* TBD  
* Enabled by default and recorded in Prometheus ; EDO to build dashboard soon; to see data in [grafana](https://grafana.ft.com/explore?schemaVersion=1&panes=%7B%2239y%22%3A%7B%22datasource%22%3A%22ded0ggc3lvlkwb%22%2C%22queries%22%3A%5B%7B%22refId%22%3A%22A%22%2C%22expr%22%3A%22container_cpu_cores_count%7Bjob%3D%5C%22cat-hq%5C%22%7D%22%2C%22range%22%3Atrue%2C%22instant%22%3Atrue%2C%22datasource%22%3A%7B%22type%22%3A%22prometheus%22%2C%22uid%22%3A%22ded0ggc3lvlkwb%22%7D%2C%22editorMode%22%3A%22builder%22%2C%22legendFormat%22%3A%22__auto%22%2C%22useBackend%22%3Afalse%2C%22disableTextWrap%22%3Afalse%2C%22fullMetaSearch%22%3Afalse%2C%22includeNullMetadata%22%3Atrue%7D%5D%2C%22range%22%3A%7B%22from%22%3A%22now-1h%22%2C%22to%22%3A%22now%22%7D%7D%7D&orgId=1) like  
  * https://grafana.ft.com/d/dedquvbhj6t4we/hako-apps-metrics?orgId=1\&from=now-1h\&to=now\&timezone=browser\&var-job=hako-web-playbook\&var-task\_family=hako-web-playbook-test-eu-west-1-web

## Configure IAM Policy

1. **Configure TaskPolicyDocument in app manifest with a policy tailored to the application:**

```
TaskPolicyDocument:
  Version: "2012-10-17"
  Statement:
    - Sid: "ReadWriteS3"
      Effect: "Allow"
      Action:
        - "s3:GetObject"
        - "s3:PutObject"
      Resource:
        - "arn:aws:s3:::another-bucket-name/*"
```

   Note : above yaml snippet needs to be modified in app.yaml. This allows IAM roles to be configured from app manifest for the accesses such as S3, ElasticCache, RDS.

3. **Update `app.yaml` to include the necessary IAM roles for S3, ElasticCache, or AWS RDS Postgres.**  
4. **Update the Hako application:**

```
hako app deploy -a hako-web-playbook -e test-eu-west-1
```

5. **Verify tasks can access the resources they need.**  
 


## Update deployment pipeline to deploy container to AWS– to be tested

* Update CI/CD pipeline to deploy published image from Cloudsmith to ECS using hako-orb (hako/deploy\_image job)  
* Ensure the pipeline includes steps for rolling updates and rollback mechanisms.  
* Validate the deployment process in staging before production.

## Test and Validate

* Conduct thorough testing of the application in the hako environment.  
* Validate that all services are running as expected.  
* Perform end-to-end testing to ensure no issues are present.

## Add ops monitoring

### **1\. Setup New Pingdom Checks**

[Pingdom](https://heimdall.ftops.tech/) is used for uptime monitoring and response time tracking.

#### **Steps to Set Up a Pingdom Check:**

1. **Log in to Pingdom** at [https://my.solarwinds.cloud](https://my.pingdom.com).  
2. Go to **Monitoring → Uptime** and click **Add New Check**.  
3. Configure the check:  
   * **Check Type**: HTTP(s), Ping, DNS, etc.  
   * **URL/IP**: Enter your AWS app’s domain (e.g., `https://<url for the application>`).  
   * **Check Frequency**: Set a preferred interval (e.g., 1 minute).  
   * **Alerting**: Add email or Slack alerts.  
4. Click **Create Check** to activate monitoring.

#### **Test the Pingdom Check via API**

```
curl -X GET "https://api.pingdom.com/api/3.1/checks" \
-H "Authorization: Bearer YOUR_API_KEY"
```

---

### **2\. Setup New Heimdall Checks :** Setup new Heimdall checks

[Heimdall](https://heimdall.ftops.tech/) is used for system health monitoring.

#### **Steps to Configure Heimdall:**

1. Log in to your **Heimdall instance**.  
2. Navigate to **Settings → Services**.  
3. Click **Add New Service** and provide:  
   * **Service Name**: e.g., `Heroku Web App`  
   * **Service URL**: `https://<url for the application>/__gtg (or __health)`  
   * **Check Interval**: Set polling frequency.  
4. Enable **notification alerts** for Slack, Email, or PagerDuty.  
5. Click **Save** to activate the check.

---

### **3\. Verify Monitoring is Working**

* Check the **Pingdom dashboard** for uptime status.  
* Use **Heimdall logs** to confirm health checks.  
* Run API calls to verify response times:

```
curl -X GET "https://https://<url for the application>/__gtg"
```

## Update Biz-Ops

* Architecture docs  
* Monitoring docs  
* Operational Runbooks

  13. ## Switch traffic over (all at once)

* Update Origin Host settings in Fastly to point to the new ECS service.  
* Configure Tyk API Gateway to route traffic to the new Host ECS service.  
* Monitor traffic and performance during the switch.


#### [**Fastly**](https://github.com/Financial-Times/fastly) **Configuration [Example](https://github.com/Financial-Times/fastly/blob/e3594a538875483a408a5f42d78b4fc04824c771/terraform/services/professional-licence-finder/main.tf#L35)**

```
module “professional-licence-finder” {
  source  = “git@github.com:Financial-Times/fastly//terraform/modules/services/fastly-service?ref=v2.16.2"
  name	= “find-your-subscription.ft.com”
  domains = [“find-your-subscription.ft.com”]
  origins = {
    “single-origin” = {
    type = “standard”
    backends = [{
        host = “pro-licence-finder.herokuapp.com”
    }]
    }
  }
  rate_limit	= 80
  rate_limit_as = 80
  waf = {
    site = “ft_professional”
  }
}
module “professional-licence-finder-staging” {
  source  = “git@github.com:Financial-Times/fastly//terraform/modules/services/fastly-service?ref=v2.16.2"
  name	= “find-your-subscription-staging.ft.com”
  domains = [“find-your-subscription-staging.ft.com”]
  origins = {
    “split-origin” = {
    type = “standard-health-check”
    backends = [
        {
        host          	= “pro-licence-finder-stag.herokuapp.com”
        health_check_path = “/__gtg”
        weight        	= 50
        },
        {
        host          	= “pro-licence-finder.eu-1.professional-test.ftweb.tech”
        health_check_path = “/__gtg”
        weight        	= 50
        }
    ]
    }
  }
  rate_limit	= 80
  rate_limit_as = 80
  waf = {
    site = “ft_professional”
  }
}

```

Note : above is for a 50-50 traffic split.

## Switch traffic over (progressive switch)

* Configure route53 DNS weighted routing between Heroku and AWS endpoints  
* Fastly \-\> Route53 \-\> Either Heroku or AWS origin  
* [Tyk](https://tech.in.ft.com/tech-topics/authentication/ft-api-gateway/api-management) \-\> Route53 \-\> Either Heroku or AWS origin -->