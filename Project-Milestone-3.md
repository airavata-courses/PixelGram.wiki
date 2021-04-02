## Tasks

Dockerized all Microservices and pushed them to the docker hub

Established CI/CD pipeline using Jenkins

Deployed containerized microservices using OpenShift

Automation Scripts for management of VMs and Deployment of OpenShift

Deployed entire system on vanilla Jetstream VMs

For milestone 3,
Our first step was to create dockerized versions of each micro-service and the front-end. 
After that, we integrated all microservices to be continuously deployed using Jenkins.
Thus, Jenkins provided continuous deployment by pushing every new git commit into the docker hub (docker registry),
after which Each new build inside the docker hub will be deployed into the Openshift cloud container & orchestration platform.

![Flow](https://github.com/airavata-courses/PixelGram/blob/developer/Milsestone3_flow.JPG)

Flow description:
1. Push commit on Github repo the new code
2. This will trigger a new  Jenkins build for building new docker images
3. Jenkins will also check on the test cases written for that image before pushing the image on Docker Hub (part of CI)
4. Once CI is done, Jenkins continuously deploys the new microservice images from docker Hub on Openshift platform.
5. Then Jetstream VM instance is created to provide the resources for the deployed services.



## Getting Started

## Steps to setup Openshift

## Steps to setup Jenkins


### Jenkins jobs to build the microservices and front-end of PixelGram Application:

These jobs are triggered on the git commit

[jobs screenshot]

## Steps to create an instance on JetStream






