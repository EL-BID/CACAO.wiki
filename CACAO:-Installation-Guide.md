# CACAO: Installation Guide

# Components

##

**CACAO** is a web platform containing multiple parts, all of them encapsulated into DOCKER containers.

It's possible to install CACAO in different environments: it could be a single server or a cluster with multiple coordinated machines.

It's possible to run CACAO using different orchestrators, such as Kubernetes, but in this document we will be using the ' **Docker Compose**'.

For reference, these are the different parts that will be running as a whole system once the installation completes:

- CACAO 'web' application (frontend)
- CACAO 'validator' micro service
- CACAO 'etl' micro service
- ElasticSearch (at least 3 instances are recommended)
- Kibana (at least 1 instance is recommended)
- Reverse-proxy NGINX
- Eureka server (discovery)
- Zookeeper
- KAFKA

Each of these components may be executed as 'multiple instances' depending on the workload. For example, in order to increase the incoming throughput and distribute the processing power in different machines, it's possible to run multiple instances of CACAO 'validator' and CACAO 'etl' using a 'swarm' configuration of Docker Compose. In this document we will be instantiating a simple one-server configuration.


# Minimum Requirement

##

CACAO is designed to be used in a distributed environment with multiple servers for high performance. But it's also possible to run CACAO with less hardware resources.

The simplest and easiest configuration of CACAO deployment consists of one single server with the following hardware characteristics:

- RAM Memory: 32 GB
- CPU: 4 cores x86\_64
- Disk: 60 GB SSD
- OS: Linux 64 bits (RedHat, CentOS or similar)
- Connectivity to the Internet and accessible externally by port 443 (SSL)
- Any public external domain name to be assigned to CACAO

It's also possible to host CACAO at a 'cloud environment' using any of these services, configured accordingly to the previous specifications. Just as an example, these would be the common choices for the 'minimum requirement' depending on the cloud provider:

- Amazon AWS: one EC2 instance of type 'm4.2xlarge' or similar
- Google GCP: one Compute Engine instance of type 'c2d-highmem-4' or similar
- Microsoft Azure: one Virtual Machine of type 'B8ms' or similar

> **NOTE**: It's discouraged to use economic ephemeral instances for hosting CACAO, such as EC2 ' **SPOT**' instances, due to their high instability.

It's also possible to run a smaller version of CACAO, with less features, for local tests (i.e. without exposing to the Internet). This small version requires only 8 GB of memory, and it's referred in this documentation as 'demo version' (for demonstrations only).


# Installation Steps

These are the steps for installation and configuration of CACAO with the minimum requirement. Please proceed using some regular Linux account (not the root account) to be associated with CACAO application services. This account should not be used by anyone else except by the system administrator.

  
## Install Firewall

The minimal rule set for a firewall running CACAO should deny all incoming connections and allow all outgoing connections. Afterwards, incoming connections with the SSH, HTTPS and HTTP should be allowed.

For this minimal setup, the _ **Uncomplicated Firewall** _ ( **ufw** ) will be used. The following commands install **ufw** and configure it.

> **Note** : if you are running CACAO using **Amazon** EC2, use the following command line in replacement to the first one:
```
sudo amazon-linux-extras install epel -y
```

```
sudo yum install epel-release -y

sudo yum install --enablerepo="epel" ufw -y

sudo ufw default deny incoming

sudo ufw default allow outgoing

sudo ufw allow ssh

sudo ufw allow https

sudo ufw allow http

sudo ufw enable
```
When prompted, confirm the last command (with 'y' and 'ENTER').
```
sudo systemctl enable ufw
```
  
## Install GIT and Unzip

Just in case you don't have GIT or Unzip installed yet, follow these steps in order to install it. You may skip this chapter if you already have GIT and Unzip installed. This is a fast set of operations that may be completed in a few seconds.
```
sudo yum update -y

sudo yum install git -y

sudo yum install unzip -y
```
  
## Install DOCKER

Just in case you don't have DOCKER installed yet, follow these steps in order to install it. You may skip this chapter if you already have Docker and Docker Compose installed.

Very briefly, these are the command lines for updating, configuring and installing Docker and Docker Compose and making it available at soon as the system reboots. This is a fast set of operations that may be completed in a few seconds.
```
sudo yum update -y

sudo yum install docker -y

sudo service docker start

sudo usermod -a -G docker $USER

sudo systemctl enable docker
```
If you are using an operating system that does not have Docker by default, such as Rocky Linux 10, use the commands below to install it.

```
sudo dnf update -y

sudo dnf install -y dnf-plugins-core

sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

sudo usermod -a -G docker $USER

sudo systemctl enable --now docker
```
\<logout and and login again\>
```
echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.conf

sudo sysctl -w vm.max_map_count=262144
```
  
## Clone the GIT repository for CACAO

If this is the first time you are installing CACAO, you have to download the source code from the GIT repository. Just proceed as follows. The first command line will prompt for a valid account credentials (login and password) with access to the GIT repository where the CACAO project is currently shared. This is a fast operation that may be completed in a few seconds.
```
git clone https://github.com/EL-BID/CACAO.git
```
In case of error with the previous command, make sure you have been granted access to the GIT repository.

After completing the source code cloning, get inside the created subdirectory in order to proceed with the commands described in the following chapters.
```
cd cacao
```
  
## Build with Docker-Compose

The following command will download all the artifacts needed and compile all CACAO modules. Downloading all the required dependencies from the public repositories may take a while. If this is the first time compiling it, it may take several minutes or a few hours to complete, depending on the Internet connection bandwidth and on other external factors.
```
docker compose build
```
Several messages will be printed to the screen while running the previous command. Just wait for all the building operation. The last successful line should be something like this:

`Successfully tagged cacao_proxy:latest`

Occasionally, Docker Compose may throw errors due to missing artifacts during compilation. If this happens, compile the projects as shown below.
```
docker compose build api

docker compose build plugin_account

docker compose build es01 es02 es03

docker compose build kibana

docker compose build kafka

docker compose build eureka

docker compose build validator

docker compose build web
``` 

## Configure the public domain name

It's important to have an external public domain name to be assigned to CACAO. This will be used for automatically issuing a valid certificate related to the provided domain name (the SSL certificate is managed by CACAO itself). Let's say it's called ' **CACAO.MYDOMAIN.ORG**' (please don't simply copy this name, but use your own name instead). So you may configure this domain with a command line like this (just replace the fictious domain name with the actual one):
```
echo URL=CACAO.MYDOMAIN.ORG >> .env
```
In case you are using a domain created by the domain provider 'DUCKDNS.ORG', you need to provide the 'access token' to the user account that have created the domain name. It's a sequence of characters (letters, numbers and digits) and must be inserted into the environment property called 'DUCKDNSTOKEN', like this (the 'XXXXX' here denotes the access token to the DUCKDNS service, which should be replaced by the actual token in this case).
```
echo DUCKDNSTOKEN=XXXXX >> .env
```
In case you are using a domain created elsewhere (e.g. a domain name managed by your organization), you need to provide (edit or create) an additional configuration file called 'docker-compose.override.yml' located at the same place as the existing file 'docker-compose.yml' and inform the following contents:
```
version: "3.8"
services:
  proxy:
    environment:
      - VALIDATION=http
```
> IMPORTANT: the content above must preserve the same 'identation' provided (i.e. the same number of 'white spaces'), otherwise it will fail.

In this case you don't need to provide a specific 'access token'.

You can bypass this configuration if you are only interested on the 'demo version' deployment, for running only as localhost.

  
## Initialize additional CACAO configuration files

Each of the CACAO micro services has its own configuration files. In order to get started, just create initially empty configuration files using the following command lines:
```
touch app_config_web app_config_validator app_config_etl
```
  
## Miscellaneous configurations for resolving some issues

Depending on the deployment environment, there is a possibility to occur a failure in synchronizing the system clock with external server (e.g. Google's) clocks. It may happen while trying to use CACAO with OpenId providers such as Google OAUTH service. The error message may be something like this:
```
An error occurred while attempting to decode the Jwt: The ID Token contains invalid claims:
```
In order to prevent this error, execute:
```
sudo systemctl enable --now chronyd

systemctl status chronyd
```
  
## Start all the components with Docker-Compose

The following command line starts all CACAO services at once. This command make take a few minutes to complete.
```
docker-compose up -d
```
By the end, it should print something like this:
```
Creating cacao_api_1 ... done
Creating es02                   ... done
Creating zookeeper              ... done
Creating es03                   ... done
Creating eureka                 ... done
Creating es01                   ... done
Creating cacao_plugin_account_1 ... done
Creating kibana                 ... done
Creating kafka01                ... done
Creating web                    ... done
Creating validator              ... done
Creating etl                    ... done
Creating proxy                  ... done
```

As an alternative to the previous command line, if you are only interested on the 'demo version' deployment, without the requirement to expose CACAO to the Internet and with more relaxed security measures (i.e. without automatic updates of SSL certificates, etc), you may use the following command line instead:

```
docker-compose -f demo.yml up -d
```

The previous command line will only start one instance of ElasticSearch (not 3 of them, as the default deployment) and it won't start the 'proxy' component (which means it will be less secure, so you should be careful about this option). In the 'demo version', the web application will be available at the port 8888 (not the default port 443) and it will use a self-signed certificate - which means the web browser will complain about the security issue. Nonetheless, it may be an quick option for strictly local testing.

  
## Check components' health status

You may check the status of all CACAO components using this command line:
```
docker ps --format "table {{.Names}}\t{{.Status}}"
```
You should expect 'Up' status in all of them. The 'uptime' should also be consistent with the time elapsed since you started all the components – except for the ' **kibana**' that will keep restarting frequently and will be fixed later.
```
NAMES       STATUS
kibana      Up 4 seconds
proxy       Up 22 minutes
etl         Up 22 minutes
web         Up 22 minutes
validator   Up 22 minutes
kafka01     Up 24 minutes
es01        Up 24 minutes
eureka      Up 24 minutes
es03        Up 24 minutes
es02        Up 24 minutes
zookeeper   Up 24 minutes 
```

Check for possible issues related to the 'proxy' component of CACAO running the following command:
```
docker logs --tail 200 proxy
```
It should end with something like this:
```
[services.d] starting services
[services.d] done.
Server ready
```

In case it reports errors, check for these common issues related to 'proxy' component:

- Check if the public domain name configured previously as an environment setting 'URL' inside the file '.env' is a valid domain name. Some ephemerous domain names may not be accepted (such as those created by Amazon AWS EC2 ending with ' **.compute.amazonaws.com**').
- Check if the network gateway to this host is not blocking the inbound traffic to ports 80 (HTTP) and 443 (HTTPS).
- Check for other error messages produced by the previous command line.

Check the current status of 'ElasticSearch' component of CACAO running the following command:
```
docker exec -it es01 curl http://es01:9200/_cluster/health?pretty
```
This should output something like this (most important one is 'status'):

```
{
  "cluster_name" : "es-docker-cluster",
  "status" : "green",
  "timed_out" : false,
  "number_of_nodes" : 3,
  "number_of_data_nodes" : 3,
  "active_primary_shards" : 17,
  "active_shards" : 34,
  "relocating_shards" : 0,
  "initializing_shards" : 0,
  "unassigned_shards" : 0,
  "delayed_unassigned_shards" : 0,
  "number_of_pending_tasks" : 0,
  "number_of_in_flight_fetch" : 0,
  "task_max_waiting_in_queue_millis" : 0,
  "active_shards_percent_as_number" : 100.0
}
```

If the status is not 'green', you should check the produced 'LOG' for this component, using this command line:
```
docker logs --tail 200 es01
```
In case it reports errors, check for these common issues related to 'ElasticSearch component:

- Check if there is enough free space on disk. ElasticSearch will complain if there is less than 10% of disk space available.
- There are actually three instances of ElasticSearch running by default inside CACAO under the 'minimum requirements'. They need some time to synchronize. If you just started all the components at once, just wait a few more seconds.

Open a browser window in your desktop and type in the URL to CACAO. It will depend on the public domain name you have configured before. Let's say it's called ' **CACAO.MYDOMAIN.ORG**', you would type something like this:

https://cacao.mydomain.org

It should open the first page of CACAO, like this:

![image](https://user-images.githubusercontent.com/23564485/200210709-30729850-7db6-415f-8771-f3b7a0d0d730.png)

If you have deployed the 'demo version', the URL will be different, like this one:

https://localhost:8888/


If the first page screen is not showing, check the error message. These are common issues that may arise at this stage:

- The domain name you provided is being blocked by your local network policies. Try to access using other devices, such as your smartphone (as long as it's not connected to the same network as your browser's desktop).

- The server-side network may be blocking the inbound traffic to port 443 (HTTPS). Check for the corresponding network configurations. For example, for some 'cloud environments' it's possible to configure 'Group Security Policies' and configure the rules to admit the inbound traffic.

- The internal CACAO components may have started in some unstable way. It may present a page like this:

![image](https://user-images.githubusercontent.com/23564485/200210787-fd0db1ef-050e-4f66-aba3-5bcddf3d29aa.png)


In this case, you may try a quick fix running the following command line:
```
docker exec -it proxy /usr/sbin/nginx -c /config/nginx/nginx.conf -s reload
```

> **Note** : if you did the 'demo version' deployment, you are already done. There is no need to keep following the next sessions. But keep in mind that this 'demo version' deployment is less secure, so it should not be used in hosts exposed to the Internet.

  
## Hardens protection for all the internal components

The previous steps we enough to raise the environment in a minimal working state, but still incomplete with regard to security requirements. Even though the frontend 'web' component is being served by a secure SSL connection, the internal components related to ElasticSearch and Kibana are not yet configured the same way. So let's make some additional changes in order to enable the SSL protocol for the internal components related to ElasticSearch as well as to enable the RBAC (Role Based User Authentication) inside them.

Let's start by creating self signed certificates for every component in the ElasticSearch stack:
```
docker cp conf/instance.yml es01:/usr/share/elasticsearch/config/instance.yml

docker exec -it es01 /usr/share/elasticsearch/bin/elasticsearch-certutil cert --keep-ca-key --pem --in /usr/share/elasticsearch/config/instance.yml --out /usr/share/elasticsearch/CERT/certs.zip
```
Confirm with 'Y' if prompted to create 'CERT' directory where it will save the generated certificates for all the internal components.

Copy certificate files to local directory at host and uncompress it.
```
docker cp es01:/usr/share/elasticsearch/CERT/certs.zip conf/certs.zip

unzip conf/certs.zip -d conf
```
> **Note** : If ' **unzip**' is not recognized as a valid command, install it first (e.g.: yum install unzip)

Copy certificate files to each node of ElasticSearch and Kibana. In order to do this more easily, use the provided 'copy\_certs.sh' script.
```
chmod u+x conf/copy_certs.sh

conf/copy_certs.sh
```

```
docker stop kibana

docker run -d -it --name temp-kibana --rm -v cacao_kibana-conf:/dest -w /dest alpine /bin/sh

docker exec -it temp-kibana mkdir -p /dest/certs

docker cp conf/ca/ca.crt temp-kibana:/dest/certs/ca.crt

docker cp conf/ca/ca.key temp-kibana:/dest/certs/ca.key

docker cp conf/kibana/kibana.crt temp-kibana:/dest/certs/kibana.crt

docker cp conf/kibana/kibana.key temp-kibana:/dest/certs/kibana.key

docker stop temp-kibana

docker compose up -d kibana

```
After all the certificates have been copied, stop the running components with this command:
```
docker-compose stop web etl validator kibana es01 es02 es03
```
> **Warning** : never ever run 'docker-compose **down'** with this deployment, otherwise you may loose important data.

Make the SSL configurations to be used by default, running the following command line:
```
cp docker-compose.override.ssl.yml docker-compose.override.yml
```
> **Warning:** If you have already created a file named 'docker-compose.override.yml' (you probably did it if you are using a domain name provided by your organization), than you should merge the contents of both files (your existing 'docker-compose.override.yml' file and the 'docker-compose.override.ssl.yml' file) into one (the 'docker-compose.override.yml' file).

> **Warning:** If you are using a customized version of 'docker-compose.yml', you may need to check the contents of 'docker-compose.override.ssl.yml' and see if they match you current configuration (e.g. check the services names and the number of their instances).

Start the ElasticSearch nodes (and only them).
```
docker-compose up -d es01 es02 es03
```
Access shell inside ElasticSearch Docker container
```
docker exec -it es01 /bin/bash
```
Generates random passwords for ElasticSearch componentes.
```
/usr/share/elasticsearch/bin/elasticsearch-setup-passwords auto -u "https://es01:9200"
```
When prompted, confirm with 'y' and ENTER

> **VERY IMPORTANT!!!** The previous command will print all the passwords at the console. COPY AND PASTE these random passwords to a safe notepad to continue with the configuration. You will only have this chance. After all the configurations are done, you SHOULD delete these annotations.

Take note of login and passwords for all user accounts that were generated (most important ones: **'elastic'** and **'kibana'** )
```
Changed password for user kibana
PASSWORD kibana = *************************

Changed password for user elastic
PASSWORD elastic = *********************************
```
Exit shell from ElasticSearch Docker container.
```
exit
```
> **VERY IMPORTANT!!!** In this installation guide you will be saving passwords in one file stored locally at the host. It's important to make this file inaccessible by other users. A better approach is to use a key vault for storing the secrets. Depending on the environment where CACAO is installed, there may be external providers of 'key vault' solutions, such as Microsoft Azure Key Vault, Amazon AWS Secret Manager, and others. Some of them may charge for usage and requires additional configurations that is beyond the scope of this guide.

Change the permissions of the '.env' file so that only the current user and group has read/write access to it.
```
chmod 660 .env
```
Add to .env file at the host the password that was generated for **'kibana'** user. Replace {password} in the command line below with the actual password that has been generated
```
echo KIBANA_PASSWORD={password} >> .env
```
Add to .env file at the host the password that was generated for **'elastic'** user. Replace {password} in the command line below with the actual password that has been generated
```
echo ELASTIC_PASSWORD={password} >> .env
```
Test arbitrary HTTPS call to the ElasticSearch.
```
docker exec --env-file .env -it es01 /bin/bash -c 'curl -k https://es01:9200 -u kibana:$KIBANA_PASSWORD'
```
It should respond with a JSON content with some information, including something like this:
```
{
  "name" : "es01",
  "cluster_name" : "es-docker-cluster",
  "cluster_uuid" : "**********************",
  "version" : {
    "number" : "7.14.1",
    "build_flavor" : "default",
    "build_type" : "docker",
    "build_hash" : "***************************",
    "build_date" : "***************************",
    "build_snapshot" : false,
    "lucene_version" : "8.9.0",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

Start Kibana component of CACAO.
```
docker-compose up -d kibana
```
Test arbitrary HTTPS call to the Kibana.
```
docker exec --env-file .env -it kibana /bin/bash -c 'curl -k https://kibana:5601/kibana/api/spaces/space -u elastic:$ELASTIC_PASSWORD'
```
It should respond with a JSON content with something like this:
```
[{"id":"default","name":"Default","description":"This is your default space!","color":"#00bfb3","disabledFeatures":[],"_reserved":true}]
```
In case of errors, check the LOG entries of Kibana for possible error messages:
```
docker exec -it kibana tail /usr/share/kibana/logs/kibana.log
```
Common errors at this stage may be related to:

- Wrong login/password. Check if you have used the correct password that has been randomly generated. The password generated for the 'elastic' user is different than the password generated for the 'kibana' user.

- Certificate files may be missing inside Kibana component – please check if you did the 'copy\_certs' step before.

- Did not wait enough time for Kibana to start. If you have just started the Kibana component, please wait a few seconds before trying to reach it.

Configure the other CACAO components in order to include all required access to ElasticSearch internal components.
```
echo 'es.user=elastic' | tee -a app_config_web app_config_etl app_config_validator

echo 'es.password=${ELASTIC_PASSWORD}' | tee -a app_config_web app_config_etl app_config_validator

echo 'es.ssl=true' | tee -a app_config_web app_config_etl app_config_validator

echo 'es.ssl.verifyhost=false' | tee -a app_config_web app_config_etl app_config_validator
```
Start the remaining CACAO application components.
```
docker-compose up -d web etl validator
```
Check the LOG entries for errors.
```
docker logs --follow web
```
It should eventually produce messages like these:

``` 
/\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v2.5.4)

11-Mar-2022 20:46:41.696  INFO --- [           main] o.i.c.w.WebApplication                   : Starting Application v1.0 ...

11-Mar-2022 20:47:21.011  INFO --- [           main] o.i.c.w.WebApplication                   : Started Application in 41.645 seconds 

You may press <CTRL+C> after seeing these messages in order to stop the previous LOG command.
``` 

Start the proxy component
```
docker-compose up -d proxy
```
Try to access CACAO using your browser, just like you did before. In case it fails with the ' **Bad Gateway**' error, just try a quick fix running the following command line:
```
docker exec -it proxy /usr/sbin/nginx -c /config/nginx/nginx.conf -s reload
```
  
## Setup credentials for additional OpenId/OAUTH providers

It's possible to use CACAO with an external OpenId/OAuth authentication provider, such as Google Authentication and Microsoft Azure Authentication. By doing this, it's possible to use user accounts stored externally, without the need to manage user credentials inside CACAO. In this way, CACAO does not have to deal with user passwords, but simply relies on the service provided by third parties for verifying user identity. It's not mandatory to do this kind of configuration since CACAO provides its own authentication methods. But it's something that can add ease of use to the application.

This setup is based on mutual trust between different players and will only work if all of the following statements holds regarding each one:

| **Actor** | **Description** | **Trust check** |
| --- | --- | --- |
| Authentication Service Provider | This is the company providing the authentication service. For example, it may be Google if you are using "Google Authentication", or may be Microsoft if you are using "Microsoft Azure Authentication". There are many others. | Your organization trust that this service provides reliable authentication process for verifying user's identity. |
| Client Application | Application that requires user authentication to grant access to specific functionality. This is where **CACAO** comes into play (actually your own installation of **CACAO** ). The CACAO web application is the 'client application' at the context of the authentication service. | The authentication service provider trust that the user data delivered to the client application is not misused. In case of CACAO, the only information gathered are these: e-mail address and the user name.There are no passwords and no other personal user data. |
| Users | These are the users of the client application and are required to have account at the authentication service provider. | Your organization trust that the user account validation is enough for ensuring they legitimately represent the object of their actions in the application. |

The steps necessary to configure this kind of service may vary from one provider to another. Each authentication provider may require you to sign legal terms of responsibility related to using their service (the authentication procedure of user accounts maintained under their domain) with an external application (the installation of CACAO at your own domain). There will probably be a 'contract' between you (or your company) and the authentication provider related to using this service. It's out of the scope of this manual to go through all the steps related to each authentication provider, but it will be shown how to do it with two of them for illustration purpose. You will also have to inform the URL's related to your installation of CACAO, so it needs to be done before. Eventually they will all present at some point a set of registration keys that must be configured inside CACAO. Usually these include:

- An identification of the application that is being registered (something usually called ' **client id**'). Usually it's a sequence of characters, including letters, numbers and symbols.
- A randomly generated secret for this kind of access (something usually called ' **client secret**'). Usually, it's also a sequence of characters.

Once you have obtained all the registration keys related to the authentication service, you may configure CACAO using some specific properties inside the file ' **app\_config\_web**'.

Usually, the authentication provider will not charge your organization for this kind of service. But it's important to check with your legal department if this actually applies to your situation.

Some authentication providers may also inform about an expiration date for using these application credentials (perhaps 2 years or more), so you must keep it in mind. Once it has expired, you will probably have to generate a new secret and update the CACAO configuration with it.

The configuration settings inside CACAO ' **app\_config\_web**' configuration file will look something like this:
```
spring.security.oauth2.client.registration.{provider}.client-id={client id}

spring.security.oauth2.client.registration.{provider}.client-secret={client secret}
```
The {provider} part of the configuration name will be something related to the provider's name (e.g.: 'google', 'facebook', 'azure'). The {client id} and the {client secret} are provided to you as part of the application registration steps at the authentication provider.

After changing the ' **app\_config\_web**' configuration file, you have to restart the CACAO web component using this command line:
```
docker-compose restart web
```
After the application has restarted, the login screen of CACAO will show additional entries for logging in using these different services. For example, the login screen will look like this if you have configured CACAO to use Google Authentication:

![image](https://user-images.githubusercontent.com/23564485/200211872-05d43584-bb0c-403d-9794-0339d0d1ffea.png)


It's possible to add configurations related to more than one application provider to be used by CACAO. For example, you may have configurations for both Google Authentication and Microsoft Azure Authentication. Additional login entries will be displayed for each one of them at CACAO login screen.

Just to illustrate, the following boxes summarizes some of the steps required for two common authentication providers. Please note that these instructions are based on the provider's web pages and may be outdated by the time you perform these steps.
___
**How to Setup Google Authentication (Login with Google)**

- Create a Google account and create a **Project** (see https://cloud.google.com/resource-manager/docs/creating-managing-projects).

- Configure a **'Consent Screen'** (https://console.cloud.google.com/apis/credentials/consent).

- When prompted to choose between **'Internal'** or **'Public'** application, choose **'Public'** if you want to allow users outside your organization to access the website.

- Inform the product name (e.g. " **CACAO**") and e-mail of someone of your organization.

- Upload the application **logo** (image file with size lesser than 1 MB).

- As for the "start page" field, inform the URI within your domain name. For example, if you registered ' **CACAO.MYDOMAIN.ORG**', then you will fill in: https://cacao.mydomain.org/

- As for the "Privacy Policy page" field, inform the following URI (replace only domain name according to yours and keep the rest of this URI): https://cacao.mydomain.org/privacy

- As for the "Terms of Use page" field, inform the following URI (replace only domain according to yours and keep the rest of this URI): https://cacao.mydomain.org/terms

- As for the "Authorized Domain Names" field, inform the domain name you have registered (e.g. cacao.mydomain.org).

- As for developer contact, inform the e-mail of someone in your organization who is going to support this installation.

- Click ' **Add Scope**' button.

- Choose the following **scopes** from the list of scopes:

.../auth/ **userinfo.email** (See your primary Google Account email address)

.../auth/ **userinfo.profile** (See your personal info, including any personal info you've made publicly available)

**openid** (Associate you with your personal info on Google)

- Add some initial **'test users'** from your organization for testing purposes.

- Create OAuth2 **credentials** in Credentials Page (for more information, see https://developers.google.com/identity/protocols/oauth2/openid-connect and https://console.developers.google.com/apis/credentials)

- Go to this link and create a new **OAuth2 token** : https://console.developers.google.com/apis/credentials

- Choose a name for this OAuth token (e.g. "CACAO")

- As for the "Javascript Authorized Sources" field, informs the following URI (replace only domain according to yours and keep the rest of this URI): https://cacao.mydomain.org

- Set a redirect UI according to this (replace only domain according to yours and keep the rest of this URI): https://cacao.mydomain.org/login/oauth2/code/google

- Take note of these information and keep it secret (do not publish anywhere):

**Application ID (client)**

**Secret**

- You must inform these information in the configuration file **'app\_config\_web**', at the deployment environment:

spring.security.oauth2.client.registration.google.client-id=\<copy here your application ID\>

spring.security.oauth2.client.registration.google.client-secret=\<copy here your secret\>

- Access the **'Consent Screen'** configuration page (https://console.cloud.google.com/apis/credentials/consent)

- Press the **'Publish Application'** button (it may take a while, perhaps a few days, because Google may need to verify all of the information you just provided).

- Restart CACAO as previously instructed and try to login using 'Login with Google' button at CACAO login screen.


___
**How to Setup Microsoft Azure Authentication (Login with Microsoft)**

These instructions assume you already have configured a ' **Tenant**' at Microsoft Azure for your organization.

- Create **OAuth2 credentials** registering new app (see https://docs.microsoft.com/pt-br/azure/active-directory/develop/quickstart-register-app).

- If you can't find the page for application creation, try this link: https://go.microsoft.com/fwlink/?linkid=2083908

- As for the **'type of account'** field, choose '**Accounts in any tenant (multitenant) including personal accounts (e.g. Skype, Xbox, etc.)**' if you want to make it accessible from any tenant.

- When asked, inform the following **endpoint** (replace only domain according to yours and keep the rest of this URI): https://cacao.mydomain.org/login/oauth2/code/azure

- Take note of these information and keep it secret (do not publish anywhere):

**Application ID (client)**

**Active Directory ID (tenant)**

**Object ID**

**Secret** (valid for either one year or two year)

> **IMPORTANT:** The 'secret' you need to configure in CACAO is NOT the 'secret ID', but the 'secret value' that will be presented to you only once by Microsoft (it's a one-time view only, you'll have to create another one if you miss it).

- Now it's time to configure the **consent** permission to application. Go to panel **'Permissions of API'.**

- Click que button/check mark **'Consent'.**

- Include OpenId claims ( **email** , **family\_name** and **given\_name** ) at **Token Configuration**.

- You must inform all of these information in the configuration file ' **app\_config\_web**', at the deployment environment:

azure.activedirectory.tenant-id=\<copy here you tenant ID from Microsoft\>

spring.security.oauth2.client.registration.azure.client-id=\<copy here your client ID\>

spring.security.oauth2.client.registration.azure.client-secret=\<copy here you secret\>

azure.activedirectory.user-group.allowed-groups=Users

spring.cloud.azure.telemetry.enable=false

azure.mediaservices.allow-telemetry=false

azure.activedirectory.allow-telemetry=false

- Restart CACAO as previously instructed and try to login using 'Login with Microsoft' button at CACAO login screen.

  
## Setup File Storage

In the basic deployment and minimum setup in a single server, CACAO will use the local filesystem for storing all incoming files and also for storing the processed data. This may not be sufficient or suitable for a production environment with higher security and availability requirements, especially in a distributed environment with different machines.

There are additional settings that may be configured in ' **docker-compose.override.yml**' file in order to make use of external file systems and storage drivers. You may choose one of several possibilities. The following table summarizes some of these options. For further instructions about each option, please check the corresponding links.

| **Storage/Volume driver** | **Link for more instructions** |
| --- | --- |
| Azure File Storage | [https://github.com/Azure/azurefile-dockervolumedriver](https://github.com/Azure/azurefile-dockervolumedriver) |
| BeeGFS parallel file system | [https://github.com/RedCoolBeans/docker-volume-beegfs](https://github.com/RedCoolBeans/docker-volume-beegfs) |
| Blockbridge | [https://github.com/blockbridge/blockbridge-docker-volume](https://github.com/blockbridge/blockbridge-docker-volume) |
| Ceph and NFS | [https://github.com/contiv/volplugin](https://github.com/contiv/volplugin) |
| DigitalOcean Block Storage | [https://github.com/omallo/docker-volume-plugin-dostorage](https://github.com/omallo/docker-volume-plugin-dostorage) |
| Google Compute persistent disks | [https://github.com/mcuadros/gce-docker](https://github.com/mcuadros/gce-docker) |
| GlusterFS | [https://github.com/calavera/docker-volume-glusterfs](https://github.com/calavera/docker-volume-glusterfs) |
| S3 | [https://github.com/rexray/rexray](https://github.com/rexray/rexray) |
| IPFS | [http://github.com/vdemeester/docker-volume-ipfs](http://github.com/vdemeester/docker-volume-ipfs) |
| VMware sSphere Storage | [https://github.com/vmware/docker-volume-vsphere](https://github.com/vmware/docker-volume-vsphere) |

  
## Server e-mail Configuration (SMTP)

The SMTP settings are used by CACAO to send e-mail to users whenever necessary (e.g.: for password recovery).

CACAO requires an external SMTP service for this task. Some SMTP service providers (such as Google's GMAIL) offer the possibility to integrate with external applications, such as CACAO. It's probably a better idea to use a SMTP service provided by your own organization instead of a public external service.

> **Note** : If you are using a GMAIL account for this purpose, you also need to activate one security option inside you GMail service: the ' **less secure apps**' option. You can find this option in the following link: https://www.google.com/settings/security/lesssecureapps  
> If you are still having trouble sending e-mail using GMAIL, check your log files (web component).  
> If you see errors like this: 'javax.mail.AuthenticationFailedException: 534-5.7.14 '  
> Then access this: https://accounts.google.com/DisplayUnlockCaptcha

At CACAO web user interface, logged in as some 'System Administrator' user account, open the context menu, then follow this path:

- CACAO Configurations
- Server e-mail Configuration

This will open the configuration screen as follows:

![image](https://user-images.githubusercontent.com/23564485/200211955-47347bf1-2090-4ceb-bf9a-b443db7fe656.png)


Click the 'Edit' button at the bottom of the page and then configure the following fields:

- **System e-mail** : fill in some existing e-mail account.
- **SMTP Address** : fill in the hostname of the SMTP provider (e.g.: 'smtp.gmail.com' for Google's GMAIL).
- **SMTP Port Number** : fill in the port number of the SMTP service (ports 465 and 587 are frequently used for SMTPS traffic, port 25 is frequently used for unencrypted SMTP).
- **SMTP Protocol** : choose SMTPS for encrypted traffic or SMTP for unencrypted one. The former is the better.
- **SMTP Username (Account)**: fill in the account name for using the SMTP service Usually it's equal to the e-mail entered in the first field.
- **SMTP Password** : fill in your actual password of this account.
- **Use Authorization** : Indicate YES if this account requires authentication. It usually does.
- **Use TLS (Enforce security)**: Indicate YES if security should be enforced. It usually does.
- **Timeout** : Indicate some number of milliseconds to be used as 'timeout' during operation. Some number like 8000 (8 seconds) should be enough.

Click the 'Save' button at the bottom of the page in order to confirm these settings. There is no need to restart the application.

  
## Synchronization between CACAO instances

CACAO has a synchronization feature that allows a CACAO instance to periodic copy the contents from another CACAO instance. This feature is available in order to have an off-site backup of CACAO's data.

For the purposes of the Synchronization feature, the CACAO "master" is the CACAO instance with the original data that will be backed up on the CACAO "backup" instance.

To configure the feature, it's necessary to have:

- The url address for the CACAO "master".
- An API token generated by the CACAO "master" with sufficient privileges
- Another instance of CACAO (the CACAO "backcup"), running on a different location, which will receive the data from the CACAO "master".

On the CACAO "backup", logged in as some 'System Administrator' user account, open the context menu, then follow this path:

- CACAO Configurations
- Configuration for SYNCHRONIZATION with other CACAO server

This will open the configuration screen as follows:

![image](https://user-images.githubusercontent.com/23564485/200211988-0583d18e-9f83-4e36-9b54-e25f73f18f9f.png)


Click the 'Edit' button at the bottom of the page and then configure the following fields:

- " **Master CACAO address** : the url for the CACAO "master" instance.
- **API token** : the token generated by the CACAO "master" instance.
- **Schedule for synchronization** : select the periodicity (none or every hour, day or week) for the synchronization process.

Click the 'Save' button at the bottom of the page in order to confirm these settings. There is no need to restart the application.

To manually start a synchronization process on the CACAO "backup", or to review the log of previous or scheduled synchronizations, logged in as some 'System Administrator' user account, open the context menu, then follow this path:

- CACAO Configurations
- Synchronization of CACAO servers

The "Synchronize now" button allows for a manual process to be started. You can choose between a full synchronization, or a differential one starting from the last synchronization. It is also possible to choose a single context and start a synchronization processes only for this context.


# Tax Administration Specific Setup

CACAO is highly customizable for each Tax Administration. There are several features that may be configured in different ways. Some of these configurations may be performed through the web user interface provided by CACAO with different user profiles, while others may require changes to the internal configuration files using the shell. The following table summarizes all these configuration parts.

> **Note**: A 'system rebuild' is the same as executing ' **docker-compose build**' at the project root using the host shell. A 'system restart' is the same as executing ' **docker-compose restart**' at the project root using the host shell.
___
**Configuration Aspect**

Address and name of the Tax Administration in the footer of the first page and in the footer of the other pages.

**How to Configure**

Append from file "web/src/main/resources/site-info.txt" to "app\_config\_web":
```
cat web/src/main/resources/site-info.txt >> app_config_web
```
For Spanish language:
```
cat web/src/main/resources/site-info-es.txt >> app_config_web
```
Change the following properties at the file ' **app\_config\_web**':
```
app.name=...
app.full.name=...
app.start=...
app.description=...
ta.short.name=...
ta.full.name=...
ministry.short.name=...
ministry.full.name=...
ta.full.country=...
ta.full.address=... 
```

**Who may Configure**

Developer or someone with access to the code repository.

**Additional action needed?**

Requires a 'system rebuild' and a 'system restart'.

___
**Configuration Aspect**

Configure personalized qualifiers for taxpayers categorization

**How to Configure**

Append from file "web/src/main/resources/qualifiers.txt" to "app\_config\_web":
```
cat web/src/main/resources/qualifiers.txt >> app_config_web
```
For Spanish language:
```
cat web/src/main/resources/qualifiers -es.txt >> app_config_web
```
Change the following properties at the file ' **app\_config\_web**':
```
taxpayer.qualifier.1=
taxpayer.qualifier.2=
taxpayer.qualifier.3=
taxpayer.qualifier.4=
taxpayer.qualifier.5= 
```
**Who may Configure**

Developer or someone with access to the code repository.

**Additional action needed?**

Requires a 'system rebuild' and a 'system restart'.

___
**Configuration Aspect**

Logo image presented in the first page and in the header of the other pages.

**How to Configure**

Provide two image files with different sizes replacing those ones located at module 'web' of CACAO source code (location: /web/src/main/resources/static/images):
Cacao-logo.png(551 x 500 pixels)Cacao-logo-small.png(276x250 pixels)

**Who may Configure**

Developer or someone with access to the code repository.

**Additional action needed?**

Requires a 'system rebuild' and a 'system restart'.

___
**Configuration Aspect**

Institutional page 

**How to Configure**

Change the following HTML contents with text related to the Tax Administration. This file is located at module 'web' of CACAO source code (location: /web/src/main/resources/templates/legal):
institutional.html 

**Who may Configure**

Developer or someone with access to the code repository.

**Additional action needed?**

Requires a 'system rebuild' and a 'system restart'. 

___
**Configuration Aspect**

SMTP Settings 

**How to Configure**

Change the SMTP settings using the web user interface of CACAO, logged in with some user account with the System Administrator profile.The SMTP configuration page can be located using the context menu, sub-menu 'CACAO Configurations', item 'Server e-mail configuration'.

**Who may Configure**

System administrator 

**Additional action needed?**

Just save the settings at the user interface. 

___
**Configuration Aspect**

Document Templates 

**How to Configure**

Create and edit as will any number of document templates using the web user interface of CACAO.The Document Template configuration page can be located using the context menu, item 'Document Templates'.

**Who may Configure**

System administrator or Technical support 

**Additional action needed?**

Just save the settings at the user interface and 'activate' the template.

___
**Configuration Aspect**

Domain Tables 

**How to Configure**

Create and edit as will any number of domain tables using the web user interface of CACAO.The Domain Table configuration page can be located using the context menu, item 'Domain Tables'.

**Who may Configure**

System administrator or Technical support 

**Additional action needed?**

Just save the settings at the user interface and 'activate' the template. 


## Customizating the icons displayed in CACAO

CACAO has some files with images that are displayed in different places. These files are stored inside the folder /web/src/main/resources/static/images. Some of these images are very common ones, but some are specific to a Tax Administration, which means it may be necessary to replace them in different deployments.  
Fortunately you don't have to change lines of source code nor even the internal files in order to change these images. These files are referred by application properties. So, just like the previous session, these settings may be customized via app_config properties. The properties related to logo files are the following:

|Property name in 'app_config_web'|Description|Default value|
|-----------------------------|-----------|-------------|
|logo.cacao    | This is the application logotype. It's displayed on the front page and also inside the internal pages. | images/background_image.jpg | 
|logo.cacao.small    | This is a smaller version of the same logotype referred by logo.cacao. | images/Cacao-logo-small.png | 
|logo.miniature	  | This is a miniature of the application logotype. It's displayed on the browser in some situations (e.g. when you are saving it as a 'favourite'). This is the only image that must be presented in '.ICO' file format. | /images/favicon.ico |
|logo.ta  | This is the image of the Tax Administration. It *MUST* be replaced. The default is the IADB logo. | /images/IDB White.4df387c76316.svg |

In order to replace the logotype, you must perform two tasks: a) provide the file with the image to be used (must be either PNG or JPEG file formats) and b) provide the corresponding application property referring the file.

The first task (providing the image to be used) may be accomplished with the following steps:

1. Create a directory in the host computer for storing all the image files. For example, you may create a directory 'my-images' inside the directory where you installed CACAO. Save all your image files inside this directory, but nothing else, because this directory will be exposed to the Internet.

2. Change the 'docker-compose.override.yml' file in order to create a 'bind mount' of this local directory into the container related to the 'web' component of CACAO. This is accomplished by including one line inside the session 'services > web > volumes'.  
The way you provide the location of the local directory is according to the following pattern:
```
name1:name2:mode
```
Where 'name1' is the absolute or relative path to the local directory with image files, 'name2' is some name that will be mapped inside CACAO (we will refer to this name later on), and 'mode' is the internal notation for the permissions (we will use 'ro' to indicate 'read only' permission).  
To sum up, please look at the following example of how to configure this inside the 'docker-compose.override.yml' file:

```
services:
  web:
    volumes:
      - ./my-images:/var/my-images:ro
```
In the previous example you defined that the local directory called 'my-images' located at the same level as the file 'docker-compose.override.yml' must be bound to the container internal directory '/var/my-images' with read-only rights (since the application doesn't need to change it at all).

This is another example mapping a directory at a different location '/usr/lib/images-for-cacao'.

```
services:
  web:
    volumes:
      - /usr/lib/images-for-cacao:/var/my-images:ro
```
In the previous example you defined that the local directory called 'images-for-cacao located inside the local absolute directory '/usr/lib' must be bound to the container internal directory '/var/my-images' with read-only rights.

The second task (referring the files with the custom images) may be accomplished with the following steps:

1. Edit the file 'app_config_web' and includes a new line for the internal property 'images2.location'. This property tells to CACAO where it should look for additional image files.   

**Important**: the location informed with the internal property 'images2.location' is **not** the location at your host computer, but the name you provided in the docker-compose' configuration file after the first colon (the name2 of the pattern). In both of the previous examples it was '/var/my-images'. So, if you followed the previous examples, this property should be set like this:
```
images2.location=file:/var/my-images
```

2. Edit the file 'app_config_web' and includes new lines for each of the property you want to change. Each line must start with the property name you want to change (e.g. 'logo.ta'), followed by the equal sign '=', followed by the location of the file and the file name.  

**Important**: since you have already provided the previous property 'images2.location', CACAO will then use the fixed prefix name '/images2/' as alias to the actual location of the images. Because of that, all the other properties related to images will always refer to the constant location '/images2', regardless of the actual names you provided before.

The following example shows how to change some of these properties:
```
logo.cacao=/images2/my-logo-for-ta.png 
logo.cacao.small=/images2/my-logo-for-ta-small.png  
```

In the previous example we have replaced both logotypes. The file names must correspond to the names of the actual files. The location is fixed '/images2', because CACAO creates this name as an alias to the actual location.

3. Restart the application if it's already running.

After doing changes to the 'app_config_web' file and to the 'docker-compose.override.yml' file, you must restart the application using the following commands:

```
docker-compose stop web

docker-compose up -d web
```

