# Milestone 5 report

## Goals

Deploying our services across both the IU and TACC instances of Jetstream (using Kubespray).

Modifying Jenkins pipeline to deploy latest versions to both IU & TACC (for keeping both in sync)

Switching between TACC and IU VMs with no disruption of services over Network Failure using “blue-green” deployments.

Testing the failure scenario

# Summary

1. In order to handle requests in cases when IU JetStream is down, we are re-deploying our application on TACC Cloud. 

2. To re-route requests towards the TACC Cloud, in case the IU cloud is down, we are making use of NGINX.

3. For TACC deployment, we cloned the exact replica of our setup on IU with a CentOS distribution running OpenShift, keeping all the attributes of the VM same.

The IP for TACC VM is xxxxxxxxxx

4. To achieve simultaneous deployment to both the TACC and IU cloud applications, we made changes to each the Jenkinsfile of each application, with an additional step of deploying the application to TACC.
Apart from this, we needed to configure Jenkins with the IP of TACC instance and provide access to Jenkins in the TACC VM via SSH.

5. With NGINX, we can achieve this functionality using the virtual server functionality. Here, we create an upstream server with the IP addresses of both the IU Cloud and the TACC Cloud .
NGINX takes care of health checks to the systems as well as making sure that requests are routed to the server which is live.
NGINX is used directly within the container of the UI instead of deploying seperately as it served our purpose.

# Testing

1. To test the application, we make the replicas of the gateway of a cluster to 0 and check if the gateway is accessible or not.

Command to set the replica of gateway-service to 0 - $kubectl scale --replicas=0 deployment/gateway-deploy.

2. Once that was done, all we need to do is fire up the UI and check if the application is running properly.

3. Following are some of the important URLs that would be required for the testing:

Cluster 1 (IU): 129.114.16.226

Cluster 2 (TACC): 149.165.171.210

SSH Command: ssh centos@<cluster_IP>

Postman Collection: [Link](https://github.com/airavata-courses/PixelGram/tree/milestone-4/IU%20TACC%20postman)

Front-End IP: http://129.114.16.226:30211/ and http://149.165.171.210:30211/

Gateway IP:   http://129.114.16.226:31462/ and http://149.165.171.210:31462/

Jenkins Instance: http://149.165.171.240:8080/