# Load-Test, Fault-Tolerance-Test, Spike-Test
## Load Testing
we have used the JMeter tool to test whether the Load is balanced for all our services.
when we send a large number of request to the services, it helps us analyse the service behaviour at heavy load.
we used the ultimate thread group plugin of JMeter to pass high load and generated few graphs to represent various parameters under the load like throughput, latency, response time etc.
### Load variation applied
<img src="https://github.com/airavata-courses/PixelGram/blob/developer/Testing-milestone4/Load%20test/cloud-download/jp%40gc%20-%20Ultimate%20Thread%20Group%20-%20LOAD.png" width="1000" height="500" />

### User service:
The below graphs have been generated for the above load 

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











