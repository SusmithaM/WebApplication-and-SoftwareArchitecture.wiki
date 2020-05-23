## Bandwidth: 
Bandwidth is the name given to the number of packets that can be transferred throughout the network. (how many packets can be transferred at once)

## Throughput: 
The quantity of data being sent and received within a unit of time (how many at a given time) 
eg: bits per sec(bps), Transactions per second(tps)

## Latency:
Time taken by a request to process (how long) or The time taken for a packet to be transferred across a network.
eg: <x> ms
* **Network Latency**: Amount of time that the network takes to send data from source to destination. When load increase, the network should be able to handle all the requests without change to latency.
* **Application Latency**: Time taken by the application to process the request.

There are more than a few ways to cut down the application latency. The first step is to run stress & load tests on the application & scan for the bottlenecks that slow down the system as a whole

When latency and throughput have a minimum presence, they aren’t much of a problem. However, the moment latency gets too high or throughput falls, then your network is going to grind to a halt. This is the point at which services will start to perform sluggishly as packets fail to reach their destination at a speed that can sustain the full operation of your network.


### Scalability:
The ability of the application to handle/withstand the increased load without effecting its latency.
* **Vertical Scaling** (scale up): increasing the power of the existing server upto its maximum limit. No code changes needed. With vertical scaling there is a risk of wntire application going down if its servers go down. This does not ensure availability all the time.
* **Horizontal Scaling** (scale out): adding more servers (can be upto infinite) to the existing resource pool. Horizontal Scaling dynamically scales with the increase and decrease in traffic, also known as Cloud Elasticity. This method of scaling always ensures the service to be up and running all the time even if some server nodes crash, which is called as High Availability.

Improve Scalability:
* Optimizing the application performance can help it to scale better under heavy loads.
* Using Content Delivery Network (CDN) to reduce latency of the application
* Combining multiple client-server requests into one instead of making trip to server for every request.
* Caching, data compression

Testing the scalability by running load tests which takes different parameters into account like: CPU usage, throughput, latency, memory usage etc during heavy load is very important to study how the system and application behaves.

### Availability:
The ability if the system to stay online despite of having network failures at its infrastructure level. This feature is a must in today's online industry.
High Availability is maintained by making :
* (systems) **fault-tolerant**: To achieve high availability a service is broken down into several microservices of different features, in that way even if 1 microservice goes down the others will still be up and running.
Fail soft: where a part of application may go down but the entire application is still up and running.
* (components) **redundant**: Duplicating a server's components and keeping them on stand-by to take over incase an active instance goes down. (fail-safe/backup mechanism) (Active-Passive High Availability mode)
* **Replication**: Having a number of similar nodes running the workload together. No passive instances. When one or more nodes go down, others bear the load. (Active-Active High Availability mode)

**High Availability Cluster**: (Fail-over cluster): contains a set of nodes which are connected with a private network called Heartbeat network, that continuously monitors each node's health and status.
Multiple HA clusters run together in one geographical zone ensuring minimum downtime & continual service.
- Avoids single point of failures.
- Shared distributed memory in a High Availability cluster helps to maintain a common state across several nodes running in a cluster.





