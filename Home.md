# CACAO Overview

##

**CACAO** is a web platform developed according to the 12-Factor design pattern (for more information about &#39;12-Factor&#39; design, see [https://12factor.net/](https://12factor.net/)). There are different parts of this application that run as autonomous internal services.

The following picture illustrates all of these internal components that are part of CACAO:


![CACAO_Overview](https://user-images.githubusercontent.com/23564485/176903615-ab35b2b7-aef1-4aec-8eb1-ad751fd1b1c4.png)

Each part of CACAO runs inside a Docker container, so it&#39;s possible to deploy the whole system in different platforms, including these options: cloud, on-premises, single-server, multiple servers.

It&#39;s possible to scale up any one of them by running multiple instances according to different needs. For example, if the &#39;validation phase&#39; becomes a bottleneck in a scenario with high workload, it&#39;s possible to start multiple instances of the component related to &#39;validation&#39;. On the other hand, to increase concurrency of multiple users, it may be necessary to start multiple instances of the component related to the frontend (the &#39;web&#39; component). So, the overall system is flexible enough to accommodate different workload needs.

The following table summarizes information about these components that are part of the CACAO infrastructure, and how they relates to each other.

| **Internal Component Name** | **Industry Technologies** | **Description** |
| --- | --- | --- |
| Proxy | NGINX, Let&#39;s Encrypt | This is the only component of CACAO infrastructure that will be directly exposed to the Internet. This component deals with the SSL certificate auto renewal process using certificates issued by Let&#39;s Encrypt Certificate Authority. NGINX is configured to be used as a &#39;reverse proxy&#39;. It redirects all the incoming requests to the internal &#39;web&#39; component. The other internal components are isolated and are not accessible from incoming requests. |
| Web | SPRING, JAVA, THYMELEAF | This is the main component of CACAO application. It&#39;s a Spring application written in Java and serves a web application (HTTP). It provides both a web user interface and a REST interface. The latter may be used directly for easier integration with other application servers. It makes use of &quot;Spring Security&quot; to strengthen many aspects of application-level security (e.g.: CSP, CSRF, RBAC, and others).The user authentication may occur in different ways:<BR>Basic credentials (login and password)<BR>OAuth2/OpenId (with external provider)<BR>Token for direct API use (for integration with external application servers)<BR>This component interacts with ElasticSearch, and Kibana using HTTP REST requests.This component interacts with Validator and ETL internal components using events streamed by KAFKA.It&#39;s also used as a proxy/gateway to Kibana user interface at some parts. |
| Validator | SPRING, JAVA | This component of CACAO is a microservice in charge of carrying out the validation procedure of the data contained in incoming file. A set of validation rules are configured at the application and applied at this phase. The outcome of this phase is a standardized general representation of the original records. This component interacts with ElasticSearch using HTTP REST requests.This component interacts with ETL internal component using events streamed by KAFKA. |
| ETL | SPRING, JAVA | This component of CACAO is a microservice in charge of carrying out the transformation of incoming parsed data to make available for use in dashboards and other built-in reports.This component interacts with ElasticSearch using HTTP REST requests.This component interacts with Web component using events streamed by KAFKA. |
| ES | ElasticSearch | This component represents the data storage for performing the analysis.It uses ElasticSearch configured as multiple nodes, holding multiple copies of data in multiple shards. The data replication ensures data loss protection and high availability. The nodes are synchronized internally using ElasticSearch features. |
| KIBANA | Kibana | This component represents the data visualization layer.It provides a toolkit for building and presenting dashboards over data published by the ETL internal component.This component interacts with ElasticSearch using HTTP REST requests.The Kibana web user interface is channeled through the CACAO &#39;web&#39; component.Kibana&#39;s role based access control is kept in sync with the CACAO &#39;web&#39; component&#39;s own control in order to keep a single sign-on. |
| KAFKA | Apache Kafka | This component is used to manage information traffic between all other internal components of CACAO and ensure that no messages are lost or duplicated. |
| ZOOKEEPER | Apache Zookeeper | This component is internally used by KAFKA. |
| Eureka | Apache Eureka | This component is used as a service registration and discovery. The purpose of this component in CACAO is just to keep a reference to all active services, in order to assist a system administrator. |
| Filesystem | \* | The CACAO file storage may reside in different locations as per the internal configuration provided by the system administrator.The basic deployment configuration makes use of the local file system on the host machine. In cluster or cloud deployment, it&#39;s possible to adopt a distributed or remote file system. |

