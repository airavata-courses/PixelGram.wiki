# Performance testing of PixelGram Application

## Load Testing
we have used the JMeter tool to test whether the Load is balanced for all our services.
when we send a large number of requests to the services, it helps us analyze the service behavior at heavy load.
we used the ultimate thread group plugin of JMeter to pass high load and generated few graphs to represent various parameters under the load like throughput, latency, response time, etc.

The goal is to understand the number of concurrent users that our application can support, and desired scalability to allow more users to access it.

### Load variation applied
A linearly increasing load has been applied to study the performance of the system with increasing load.

The load is applied in such a way that input starts with 5 users initially and ends with 1850 users.

<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/cloud-download/jp%40gc%20-%20Ultimate%20Thread%20Group%20-%20LOAD.png" width="1000" height="500" />

### User service:
The below graphs have been generated for the above load.

[1. Throughput vs load, 2. Response latency vs time, 3. Response time vs threads, 4. transactions per sec]

<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/user-login/jp%40gc%20-%20Bytes%20Throughput%20Over%20Time.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/user-login/jp%40gc%20-%20Response%20Latencies%20Over%20Time.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/user-login/jp%40gc%20-%20Response%20Times%20vs%20Threads.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/user-login/jp%40gc%20-%20Transactions%20per%20Second.png" width="400" height="400" />

### cloud service:
The below graphs have been generated for the above load [Throughput vs load, Response latency vs time, Response time vs threads, transactions per sec]

<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/cloud-view/jp%40gc%20-%20Bytes%20Throughput%20Over%20Time.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/cloud-view/jp%40gc%20-%20Response%20Latencies%20Over%20Time.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/cloud-view/jp%40gc%20-%20Response%20Times%20vs%20Threads.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/cloud-view/jp%40gc%20-%20Transactions%20per%20Second.png" width="400" height="400" />

### Image service:
The below graphs have been generated for the above load [Throughput vs load, Response latency vs time, Response time vs threads, transactions per sec]

<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/usertoimage/jp%40gc%20-%20Bytes%20Throughput%20Over%20Time.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/usertoimage/jp%40gc%20-%20Response%20Latencies%20Over%20Time.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/usertoimage/jp%40gc%20-%20Response%20Times%20vs%20Threads.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/usertoimage/jp%40gc%20-%20Transactions%20per%20Second.png" width="400" height="400" />

### Observations

As the load is gradually increased, the throughput increased and the response latency time has decreased, and the response time also decreased.

By generating more replicas of the services, we were able to achieve optimal performance.

System capability: 
when users = 500 Ramp-up time =10s loop count =10
we received an error % of 0%
<img src="https://github.com/airavata-courses/PixelGram/blob/milestone-4/Testing-milestone4/Load%20test/user%20-simple/Summary%20Report-500.png" width="500" height="500" />

when users = 1000 Ramp-up time =10s loop count =10
we received an error % of 38.33%

<img src="https://github.com/airavata-courses/PixelGram/blob/milestone-4/Testing-milestone4/Load%20test/user%20-simple/Summary%20Report-1000.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/milestone-4/Testing-milestone4/Load%20test/user%20-simple/Graph%20Results.png" width="400" height="400" />

thus we determined that our system is able to handle a maximum of around 750 users.
we increased the system performance by using 2 replicas, error % reduces to 5.04%.

<img src="https://github.com/airavata-courses/PixelGram/blob/milestone-4/Testing-milestone4/Load%20test/user%20-simple/Summary%20Report-1000%20-%20pods2.png" width="900" height="500" />

## Spike Testing










