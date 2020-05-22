## Bandwidth: 
Bandwidth is the name given to the number of packets that can be transferred throughout the network. (how many packets can be transferred at once)

## Throughput: 
The quantity of data being sent and received within a unit of time (how many at a given time) 
eg: bits per sec(bps), Transactions per second(tps)

## Latency:
Time taken by a request to process (how long) or The time taken for a packet to be transferred across a network.
eg: <x> ms
* Network Latency: Amount of time that the network takes to send data from source to destination. When load increase, the network should be able to handle all the requests without change to latency.
* Application Latency: Time taken by the application to process the request.

There are more than a few ways to cut down the application latency. The first step is to run stress & load tests on the application & scan for the bottlenecks that slow down the system as a whole

When latency and throughput have a minimum presence, they aren’t much of a problem. However, the moment latency gets too high or throughput falls, then your network is going to grind to a halt. This is the point at which services will start to perform sluggishly as packets fail to reach their destination at a speed that can sustain the full operation of your network.


### Scalability:
The ability of the application to handle/withstand the increased load without effecting its latency.
* Vertical Scaling (scale up): increasing the power of the existing server upto its maximum limit. No code changes needed. With vertical scaling there is a risk of wntire application going down if its servers go down. This does not ensure availability all the time.
* Horizontal Scaling (scale out): adding more servers (can be upto infinite) to the existing resource pool. Horizontal Scaling dynamically scales with the increase and decrease in traffic, also known as Cloud Elasticity. This method of scaling always ensures the service to be up and running all the time even if some server nodes crash, which is called as High Availability.




