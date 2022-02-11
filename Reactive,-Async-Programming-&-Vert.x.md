# Reactive, Async Programming & Vert.x

### Reactive 
- Reactive systems are Responsive, Resilient, Elastic and Message Driven - from reactive manifesto.
- With reactive programming, you observe data streams and react when a value is emitted.
- Reactive eXtension (a.k.a RX) is an implementation of the reactive programming principles to “compose asynchronous and event-based programs by using observable sequence”. With RX, your code creates and subscribes to data streams named Observables. RxJava is the RX API for Java and similar extensions are available for other languages. Spring reactor is another Java framework that supports reactive programming.
- Observables can be hot or cold. Hot streams are active before the subscription like a stock ticker. Cold streams are lazy I.e. start only when there is subscription like a file download.
- Using reactive programming does not build a reactive system but its a good practice to use a reactive style while building a reactive system.


### Asynchronous Programming
- Asynchronous programming just means that you're writing code that will not be executed immediately, as in imperative programming, but at "some point in the future".
- Reactive programming is a form of asynchronous programming. 


## Vert.x

* Why Vertx? 
	
* The reactor design pattern is an event handling pattern for handling service requests delivered concurrently to a service handler by one or more inputs. The service handler then demultiplexes the incoming requests and dispatches them synchronously to the associated request handlers. Ex: Node.js where this a single event loop thread which runs around in a loop delivering all events to all handlers as they arrive.
* In Vert.x, instead of a single event loop, each Vertx instance maintains several event loops. By default we choose the number based on the number of available cores on the machine. This is called the Multi-Reactor Pattern. 
* Node vs Vertx -  Short comings of Node that Vert.x solves
    * Vertical scaling - Inherently single threaded so uses only 1 core per server. Workaround - We can create multiple Node processes and use the Node provided cluster module to distribute work across different processes. But makes code complex.
    * interprocess communication  - When we have multiple processes then comm between processes becomes complex too.
    * Event loop - Cannot run blocking code but CPU intensive calc will block
    * Not polyglot
* The unit of deployment in Vert.x is called a Verticle. A verticle processes incoming events over an event-loop. 
* Verticles are chunks of code that get deployed and run by Vert.x. A Vert.x instance maintains N event loop threads (where N by default is core*2) by default. 
* An application would typically be composed of many verticle instances running in the same Vert.x instance at the same time. 
* Because none of the Vert.x APIs block threads that means you can use Vert.x to handle a lot of concurrency using just a small number of threads.  
* **Note that there is one event loop per thread making it multi threaded. Therefore number of event loop = no. of threads = no. of available cores x 2**
￼
![Concurrency](https://user-images.githubusercontent.com/38814086/153672202-8ef8406b-cf51-4566-b67f-e918432d4a4f.png)
![Vert x Instance](https://user-images.githubusercontent.com/38814086/153672255-5484fb04-3878-4f9d-965e-cc048ecd43e3.png)

* Even though a Vertx instance maintains multiple event loops, any particular handler (vertical) will never be executed concurrently, and in most cases (with the exception of worker verticles) will always be called using the exact same event loop. In other words a Verticle instance always executes on the assigned event loop or thread. Therefore we can write code assuming single threading.
* 2 types of verticles - Standard and worker.
* Standard verticles are assigned an event loop thread when they are created and the start method is called with that event loop. When you call any other methods that takes a handler on a core API from an event loop then Vert.x will guarantee that those handlers, will be executed on the same event loop. This also means you can write all the code in your application as single threaded. 
* A worker verticle is just like a standard verticle but it’s executed using a thread from the Vert.x worker thread pool, rather than using an event loop. designed for calling blocking code, as they won’t block any event loops. Worker verticles use a separate thread pool, which is of size 20 by default.

<img width="669" alt="Event Loop" src="https://user-images.githubusercontent.com/38814086/153672299-c933ffe0-954a-4059-8dcb-5706ff40b75c.png">

* The Vert.x event bus is the main tool for different verticles to communicate through asynchronous message passing. The event-bus allows passing any kind of data, although JSON is the preferred. 
* The event bus supports the following communication patterns: point-to-point messaging, request-response messaging and publish / subscribe for broadcasting messages.
* when network clustering is activated, the event bus is distributed so that messages can be sent to verticles running on other application nodes. In cluster mode vert relies/uses hazlecast to sync/orchestrate between nodes.

![Event Bus](https://user-images.githubusercontent.com/38814086/153672343-0705521a-cb63-4bea-94ad-98fe8f43f4af.png)


* Verticles usually have a start and stop method that are overriden. There are 2 forms of start (and stop) methods: 1 with no argument and 1 with a promise object reference. The no-argument variants imply that the verticle initialization or house-keeping phases always succeed unless an exception is being thrown. The variants with a promise object provide a more fine-grained approach to eventually signal that operations succeeded or not.
* Vertx object is the main object when using vertx and you would first embed it in your code by doing Vertx vert = Vertx.vertx(). We could also set other configs by passing it to the vertx() method.
* Similar to Node in that it has a event driven approach. Ex:

```java
vertx.setPeriodic(1000, id -> {
  // This handler will get called every second
  System.out.println("timer fired!");
}); 

server.requestHandler(request -> {
  // This handler will be called every time an HTTP request is received at the server
  request.response().end("hello world!");
});
```

* If we need to run blocking code we can use vertx.executeBlocking. An alternative way to run blocking code is to use a worker verticle. A worker verticle is just like a standard verticle but it’s executed using a thread from the Vert.x worker thread pool, rather than using an event loop.
* Coordination of multiple asynchronous results can be achieved with Vert.x futures. It supports concurrent composition (run several async operations in parallel) and sequential composition (chain async operations). 
* CompositeFuture.all takes several futures arguments (up to 6) and returns a future that is succeeded when all the futures are success and failed when at least one of the futures is failed 
* CompositeFuture.any takes several futures arguments (up to 6) and returns a future that is succeeded when one of the futures is success , and failed when all the futures are failed. It goes forward as soon as one future completes and doesn’t wait for the others.
* CompositeFuture.join takes several futures arguments (up to 6) and returns a future that is succeeded when all the futures are succeeded, and failed when all the futures are completed and at least one of them is failed 
* While all and any are implementing concurrent composition, compose can be used for chaining futures (so sequential composition)
* Ex:  
```java
fileSystem fs = vertx.fileSystem();
Future<Void> fut1 = Future.future(promise -> fs.createFile("/foo", promise));

Future<Void> startFuture = fut1
  .compose(v -> {
  // When the file is created (fut1), execute this:
  return Future.<Void>future(promise -> fs.writeFile("/foo", Buffer.buffer(), promise));
})
  .compose(v -> {
  // When the file is written (fut2), execute this:
  return Future.future(promise -> fs.move("/foo", "/bar", promise));
});
```
* Deploy Verticles programmatically - Verticle myVerticle = new MyVerticle();  vertx.deployVerticle(myVerticle);
* Data can be shared using concurrent collections as shown below
￼
![In another verticle](https://user-images.githubusercontent.com/38814086/153672464-16d8cbb4-db39-4fba-b1bd-1ddc21078066.png)

**Questions:**
1. Per the figure above, is a specific vertical always executed by a specific event loop or is it based on load? If it always goes to same event loop then doesn’t it become imbalanced as volume of reqs for all verticles won’t be the same?
2. How does, the number of event loop = no. of cores x2 work for containerized platforms? Is this still true at a container level? For example, in a 4 core node with 10 containers, how many event loops wud be there?
3. How does one data deploy verticles ? 
4. How does it scale based on load?







