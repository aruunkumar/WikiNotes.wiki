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

```javascript
var person = {  firstName:"John",    lastName: "Doe",
         fullName: function() {
         return this.firstName + " " + this.lastName; }}
var myObject = { firstName:"Mary", lastName: "Doe" }
person.fullName.call(myObject);  // Will return "Mary Doe"
```
