# Cloud, Microservices & AWS
 
## Cloud
* Cloud-native development focuses on an architecture’s modularity, loose coupling, and the independence of its services.  
* 4 tenets of cloud native design are Service based architecture, API driven communication, Container based Infra and Devops process.
* Cloud native involves using micro services, containerized apps, APIs and CI/CD.
* Attributes of a cloud native app -
    * Packaged as lightweight containers 
    * Designed as loosely coupled microservices 
    * Centered around APIs for interaction and collaboration 
    * Architected with a clean separation of stateless and stateful services 
    * Isolated from server and operating system dependencies 
    * Managed through agile DevOps processes 
    * Automated capabilities
    * Deployed on self-service, elastic, cloud infrastructure

Availability Zone vs Region - An Availability Zone (AZ) is one or more discrete data centers with redundant power, networking, and connectivity within a Region. All AZ’s in a Region are interconnected with high-bandwidth, low-latency networking.  Region consists of multiple, isolated, and physically separate AZ's within a geographic area.


## MicroServices

* An architecture that structures the application as a set of loosely coupled, collaborating services independent and self-contained.
* Can be deployed & scaled independently. Also use its own tech stack
* Isolation and fault tolerance - Failure in one microservice shouldn’t affect the whole system
* Does not expose any implementation details such as database to ensure loosely coupling
* Being self contained implies that their storage technologies are self contained as well. There are different patterns available such as DB per service or Shared DB ( Schema per service or table per service)
* Benefit of shared DB is simplicity and data consistency. But downsides include coupling with other services, inflexible to meet the storage needs of all services.
* In DB per service, each service has a separate DB that can be accessed only by that service. 
*  Private-tables-per-service and schema-per-service have the lowest overhead. Using a schema per service is appealing since it makes ownership clearer. Some high throughput services might need their own database server.
* Trade off of MSA - development simplicity vs operational complexity, i.e. service discovery, service-to-service security, observability (including telemetry and distributed tracing)
* Microservice can be implemented without REST but it is recommended
* Each microservice implements a business capability, runs in its own process, and communicates via APIs or messaging. This communication can be managed through a service mesh layer.
* Service-to-service communication is what makes microservices possible. The logic governing communication can be coded into each service without a service mesh layer—but as communication gets more complex, a service mesh becomes more valuable. 
* Service mesh is similar to API Gateway (refer Architecture & System Design page) but the main difference is that API Gateways operate at Layer 7 (App layer) and handles external traffic (aka N/S traffic) while Service mesh is at Layer 4 (Transport) and handles inter service comm. (aka E/W traffic). Mesh also handles concerns like Circuit breaker, timeouts, retries etc.
* In a service mesh, requests are routed between microservices through proxies in their own infrastructure layer. For this reason, individual proxies that make up a service mesh are  called “sidecars,” since they run alongside each service/API container inside the same pod. Taken together, these “sidecar” proxies—decoupled from each service—form a mesh network.
* Service Mesh implements client side load balancing where there is no centralized load balancer for the service. Instead the sidecars maintain awareness of all the API instances in the mesh and route traffic appropriately.
￼
<img width="363" alt="Microservice" src="https://user-images.githubusercontent.com/38814086/153636466-37f95f20-975d-4bd1-aa24-c65756d9b7f7.png">

* A service mesh is comprised of a data plane through which all traffic flows and a control plane to manage the data plane
￼
<img width="898" alt="Control" src="https://user-images.githubusercontent.com/38814086/153636492-0490b99c-e5b3-412f-afd5-fedefda16a1c.png">

* A popular service mesh offering is Istio. Istio enables organizations to secure, connect, and monitor microservices, so they can modernize their enterprise apps more swiftly and securely. It manages traffic flows between services, enforces access policies, and aggregates telemetry data, all without requiring changes to application code. Istio makes up the control plane.
* Envoy is a high performance C++ distributed proxy designed for single services and applications, as well as a communication bus and “universal data plane” designed for large microservice “service mesh” architectures. It runs alongside every application and abstracts the network by providing common features in a platform-agnostic manner.
* Systems such as Consul, Etcd, and Zookeeper can help in Service discover i.e. services find each other by keeping track of registered names, addresses, and ports
    * Services which start up register themselves with a central authority with some basic parameters such as environment & application name. 
    * App which wishes to connect with them polls the one service asking a connection against the app name and environment name 
    * This software in turn then can also ensure basic load balancing like round robin to load balance in case multiple services registered themselves with the same parameters, effectively enabling direct communication
    * These softwares generally reside in the same machine as the service so as to inherently scale and be performant, moreover since the data passed between them is fairly rudimentary they use faster protocols and are generally DNS queries. This is called client side discovery as opposed to server side discovery which normally employs a load balancer.
* Circuit breaker pattern - If Caller waits for timeouts to occur it will start using up resources such as available connections, threads etc and will respond slower to its own caller causing a cascading effect. To solve this use a circuit breaker. In this the code keeps a counter of errors in a particular service and if a threshold is reached, it “opens” the circuit and fails fast all the subsequent requests to the same service for a predetermined amount of time thereby giving the errant service time to recover. It also has a half-open state in which it lets limited traffic through to test the waters, if the response comes back healthy then the circuit is closed. CB is not just about opening and closing the circuit but also about how to handle failures/fallback. Ex: Istio provides CB capability through config (yaml) but doesn’t support fallback. Resilience4J is a good alternative that provides fallback handling.
* Disadvantages:
    * Service discovery can be difficult. - Adopt a system like above to standardize this.
    * Requires careful coordination between services for transaction that span multiple services. - Use pattern like Saga below.
    * One service failure can have a cascading effect.  - Use retries judiciously and implement failover patterns like circuit breaker. 
    * Every service has to support all the transport protocols & authentication - Solved by using a common API gateway for all services
    * Maintaining infra for each service - Use container based architecture 
    * Additional memory/Infra needs.
* Microservice Arch vs SOA
    * Fine grained vs coarse grained
    * MSA follows ‘share as little as possible’ approach while SOA is ‘share as much as possible’
    * Importance is on ‘bounded context’ vs buss functionality
    * Uses simple messaging vs use of ESB for communication.
    * Lightweight protocol vs Multiple protocols

**How to decompose the application into services?**
* Decompose by business capability and define services corresponding to business capabilities.
* Decompose by domain-driven design subdomain.
* Decompose by verb or use case and define services that are responsible for particular actions. e.g. a Shipping Service that’s responsible for shipping complete orders.
* Decompose by by nouns or resources by defining a service that is responsible for all operations on entities/resources of a given type. e.g. an Account Service that is responsible for managing user accounts.

## Patterns
* Implementing transactions that span services - use the Saga pattern.
    * Implement each business transaction that spans multiple services as a saga, which is a sequence of local transactions. Each local transaction updates the database and publishes a message or event to trigger the next local transaction in the saga. If a local transaction fails then the saga executes a series of compensating transactions that undo the changes that were made by the preceding local transactions. Compensating ten pattern described in detail below. 	
    * Choreography - each local transaction publishes domain events that trigger local transactions in other services
    * Orchestration - an orchestrator (object) tells the participants what local transactions to execute
* Implementing queries that span services:
    * API Composition - the application performs the join rather than the database. Consists of an API/app which invokes the services that own the data and performs an in-memory join of the results. An API gateway often does this function.
    * Command Query Responsibility Segregation (CQRS) - maintain one or more materialized views that contain data from multiple services. The views are kept by services that subscribe to events that each services publishes when it updates its data. 

** API Gateway** - 
    * Is the single entry point for all clients. Some requests are simply proxied/routed to the appropriate service. It handles other requests by fanning out to multiple services. 
    * Rather than provide a one-size-fits-all style API, the API gateway can expose a different API for each client. 
    * API gateway might also implement security
    * Backends for frontends is another pattern where we defines a separate API gateway for each kind of client.  
    * Insulates the clients from how the application is partitioned into microservices and the problem of determining the locations of service instances
    * Reduces the number of requests/roundtrips.  

* Service Discovery Patterns -
    * Client-side discovery - the client obtains the location of a service instance by querying a Service Registry, which knows the locations of all service instances. 
    * In One data, etcd is the service registry and the router is HAProxy as shown in diagram 2 ie. It uses server side discovery.
￼
<img width="513" alt="Pattern Client-side discovery" src="https://user-images.githubusercontent.com/38814086/153671554-9e797253-480f-4af6-8462-3053b4869089.png">

    * Server-side discovery - When making a request to a service, the client makes a request via a router (a.k.a load balancer) that runs at a well known location. The router queries a service registry, which might be built into the router, and forwards the request to an available service instance. An AWS Elastic Load Balancer (ELB) is an example of a server-side discovery router. A client makes HTTP(s) requests (or opens TCP connections) to the ELB, which load balances the traffic amongst a set of EC2 instances. Some clustering solutions such as Kubernetes and Marathon run a proxy on each host that functions as a server-side discovery router. In order to access a service, a client connects to the local proxy using the port assigned to that service. The proxy then forwards the request to a service instance running somewhere in the cluster.
￼
<img width="521" alt="Pattern Server-side discovery" src="https://user-images.githubusercontent.com/38814086/153671589-763fa409-96f2-4ee4-9422-8d3b86814e4d.png">


* **Hosting Patterns**
    * Single service Instance per host
    * Multiple service instances per host - Run multiple instances of different services on a host (physical or VM). There are various ways of deploying a service instance on a shared host including:  a. Deploy each service instance as a JVM process. For example, a Tomcat or Jetty instances per service instance. b.Deploy multiple service instances in the same JVM. For example, as web applications 
    * While multiple service instance is More efficient resource utilization, it also has drawbacks such as Risk of conflicting resource requirements, Risk of conflicting dependency versions, Difficult to limit the resources consumed by a service instance etc.
    * Serverless is another hosting pattern 
* **Cross cutting concerns Patterns **-
    * Microservice chasis pattern - Instead of handling cross cutting concerns in every micro service such as logging, tracing, metrics etc use a chassis framework that has these capabilities.
    * Externalized config - Externalize all application configuration including the database credentials and network location. On startup, a service reads the configuration from an external source, e.g. OS environment variables, etc.



**Serverless**
Stateless compute containers that are event-triggered, ephemeral and fully managed by 3rd party
BaaS vs FaaS - BaaS is more services such as Authentication, database etc that is directly used by rich client apps( mobile app or SPA) whereas FaaS is a proper app server equivalent with buss logic.
FaaS is very beneficial in event driven architectures as we can have functions respond to an event instead of running all the time.
Restriction on state. They are stateless i.e. no guarantee that state is persisted across multiple invocations.
Cannot be long running.
Cold start is also a concern with FaaS.

## AWS
 
* Ubuntu package manager is apt. Command syntax….> apt-get install nginx
* For RHEL it is yum. Ex. Yum install nginx
* Nginx is a reverse proxy server/webserver. It is an efficient web server routing multiple requests on port 80 to different application servers based on the requested domain or even route high volume internet traffic to the same domain on port 80 to multiple instances of the application server.
* Fetching data from Graphql server via POST; 
	$ curl -X POST -H "x-api-key: --REDACTED--" https://wm3mz6anrjbrfpgbewnyyrio3u.appsync-api.us-east-1.amazonaws.com/graphql -d '{ "query": "query list {\ngetTickets { ticketNumber\n pnrNumber\n }\n}"}'
	Response:
	{"data":{"getTickets":[{"ticketNumber":"12345","pnrNumber":null},{"ticketNumber":"0001020202020","pnrNumber":"ABC123"}]}}
*  
 
 
**Networking**
￼
<img width="458" alt="Route table" src="https://user-images.githubusercontent.com/38814086/153671729-d48dce32-1b2d-4a1b-91c8-7bbdb42045f3.png">

![image](https://user-images.githubusercontent.com/38814086/153671907-f734dc63-1e2b-4585-826f-5a1ac6e3fa5a.png)


**Application Load Balancer**
Enables routing to multiple applications running as containers on the same node. Useful in a microservice based system.

