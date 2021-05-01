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

## Fault Tolerance

The fault tolerance of a system can be checked by analyzing how our system behaves (what services are functioning correctly) when one or more services crashes.

The option that we had was to use Kube-Monkey, which is a tool based on Netflix's Chaos Monkey that randomly crashes a service based on certain selection and scheduling parameters. We explored this option, and even though simple, the tool did not make a lot of sense as it needed a good amount of configuration. A tool is an excellent option for complex architectures with complicated dependencies between microservices. However, since our architecture is simple and the dependencies are easily identifiable, we decided to manually decrease the number of pods of a given service to study the behavior of the system.
We used the OpenShift scale command along with Postman to test whether the system is available or not when a service is crashed.

To kill a service:
**$oc scale deploy <deployment_resource_name> --replicas=0**


### observations:
<img src="https://github.com/airavata-courses/PixelGram/blob/milestone-4/Testing-milestone4/Fault%20Tolerance.png" />

## Spike Testing
Spike Testing is a performance testing type used to test software applications with extreme increments and decrements in load. The main purpose of spike testing is to evaluate the behavior of software applications under sudden increment or decrement in user load and determine recovery time after a spike of user load. It is performed to estimate weaknesses of software applications

We have tested by giving many threads(users) to understand the behaviour of the system under different loads and to check if the application will be able to handle huge number of users all at a single time. By doing this we would be able to resolve if there are any issues that need to be resolved so that it can be deployed properly and handle many users.

Based on the tests conducted, we were able to conclude that our system can easily handle loads of 1000 concurrent user spike with an error rate of less than 0.5% for any of the requests made to the service. The systems capacity can be increased to handle work loads of around 10000 users where the error rate is quite high for a single replica. 

We used ultimate thread group to increase and decrement the load and create a spike that is sudden increase of users upto 2000
The following is the image of the ultimate thread group

<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/jp%40gc%20-%20Ultimate%20Thread%20Group.png" width="900" height="500" />



We generated few graphs to analyze the behaviour of the system in order to scale it to accommodate high loads that is many users at a single time


<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/jp%40gc%20-%20Active%20Threads%20Over%20Time.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/jp%40gc%20-%20Bytes%20Throughput%20Over%20Time.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/jp%40gc%20-%20Response%20Latencies%20Over%20Time.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/jp%40gc%20-%20Transactions%20per%20Second.png" width="400" height="400" />

### user service :

For user service we started with 300 users then 500 users suddenly increased the load to 1000 users where the error rate is less than 0.1 % till 1000 users and then for 1200 users it increased to 8 % so the user service was able to handle upto 1000 users with error rate 0

<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/Summary%20Report_300.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/Summary%20Report_500.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/Summary%20Report_1000.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/Summary%20Report%20-%201200%20for%20one%20replica.png" width="400" height="400" />

For user service we have given 5500 users and the error rate was very high for one replica therefore we increased the replicas and drastically the error reduced to 3.06% thus the system can handle more concurrent users with more replicas

<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/Summary%20Report_5300_pod%201.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/Summary%20Report_5300_%20pod2.png" width="400" height="400" />

### image service 
The image related functionalities require significant time as they are dependent on external system calls. Hence the error rate for these functionalities are higher. The error rate for 19000 users on single replica is quite high which goes down to 23 % on 2 replicas.

<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/Summary%20Report.png_1900%20_%20pod%201.png" width="400" height="400" />
<img src="https://github.com/airavata-courses/PixelGram/blob/Sravya-branch/Summary%20Report_1600_light.png_view.png" width="400" height="400" />



















