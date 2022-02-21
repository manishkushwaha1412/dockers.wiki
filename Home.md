## What is Docker 
-	Docker was first released in March 2013, it is developed by Soloman hykes and Sebastian Pahl
-	Its an open source software and available for enterprise support 
-	Docker is an open source centralized platform design to create deploy and run application 
-	Docker uses container on the host OS to run application. It allows application to use the same Linux kernel as a system on the host computer, rather than creating a whole virtual OS 
-	We can install docker on any operation system, but docker engine run natively on Linux distribution 
-	Docker written in go language 
-	Docker is a tool that perform OS level virtualization, also known as Containerization
-	Before docker man user faces, problem with the particular code run in one machine but not in another machine, docker solves that problem 
-	Docker is set of platform as a service (PAAS), that uses OS level Virtualization whereas VMware uses hardware level virtualization 

## Advantage of Docker 
-	 No pre allocation of RAM 
-	CI (continuous integration) efficiency – docker enables you to build a container image and use that image across every step of the deployment process 
-	Less cost 
-	It is light in weight 
-	It can run on physical hardware / virtual hardware or on cloud 
-	You can re-use the images 
-	It took very less time to create container 

## Disadvantage of Docker 
-	Docker is not a good solution for application that required rich GUI 
-	Difficult to manage large amount of container 
-	Docker does not provide cross platform compatibility means if an application is designed to run in a docker container on window, then it can’t run in Linux  or vice-versa 
-	Docker is suitable when the development OS and testing OS are same. If OS is different then we should use VM

## Components of Docker 
1.	### Docker Daemon (Docker Engine)
o	Docker daemon runs on the host machine OS 
o	It is responsible for running containers to manage docker services 
o	Docker daemon can communicate with other daemon 
2.	### Docker Client 
o	Docker users can interact with docker daemon through a client (it’s nothing but CLI)
o	Docker client uses command (CLI) and rest API to communicate with docker daemon 
o	When a client runs any server command on the docker client terminal, the client terminal sends these docker command to the docker daemon 
o	It is possible for docker client to communicate with more than one daemon 
3.	### Docker Host
o	Docker host is used to provide environment to execute and run applications. It contains the docker daemon, images, containers, network and storages
4.	### Docker Hub/Registry 
* Docker registry manages and store the docker images 
* There are two type of registries in the docker 
1. Public Registry – public registry is also called docker hub and any one can access that 
1. Private Registry – it is used to share imaged within enterprise ( a companies will take this type registry so that only its employee can use but not publicly)
5.	### Docker Images
* Docker images are read only binary template used to create docker container 
* Single file with all dependencies and configurations required to run a program 
* Ways to create an images
1. Take image from docker hub 
1. Create image from docker file 
1. Create image from existing docker container 
6.	### Docker Container 
1. Container hold the entire package that is needed to run the application 
1. In other words, we can say that the image is a template and the container is a copy of that template 
1. Container is like a virtual machine 
1. Images become container when they run to docker engine 


## Docker Commands  
-	**To see all images in local machine**  - docker images 
-	**To find out images in docker hub**  - docker search jenkin (give name what you want to search )
-	**To download images from docker hub to local machine** – docker pull jenkin (software name which you want to pull)
-	**To give name to container** – docker run -it –name {name you want to give} {image name} /bin/bash   -> where -it (we can write -I and -t both )means interactive mode terminal 
o	Run -> create + start 
-	**To check service is started or not** – service docker status 
-	**To start docker service** – service docker start 
-	**To start container** – docker start {container Id }
-	**To see docker bridge** - docker inspect bridge
-	**To go inside container** – docker attach {container ID }
-	**To see all container** – docker ps -a
-	**To see running container** – docker ps     -> where ps is process status 
-	**To stop container** – docker stop {containerId }
-	**To delete container** – docker rm {containerID}
-	**To check OS used by container** – cat /etc/os-release
-	**Going inside container as also done with** – docker attach {containerId}
-	**Stop all running container** – docker stop $(docker ps -a -q) -- $ is nothing but its creating in a loop to quit all container 
-	**Delete all stop container** – docker rm $(docker ps -a -q)
-	**Delete all images** – docker rmi -f $(docker images -q)
-	**Check image file difference in baseimage and changedimage** – docker diff {containerId}
o	**Moment you give above command and if any change then it might show as below** 
1. C /root
1. A /root/.bash-history
1. C /tmp
1. D /abc 
1. Where C-> Change, A- Amend or addition, D – deletion 
-	**Create image of this container** – docker commit {containerId} 
o	If you want to give image id then – docker commit {containerId} {imagename}
-	**Create container from image** – docker run -it –name {conatinername} {imagename} /bin/bash
-	**Create a volume from docker file** – VOLUME [“/myvolume”]
-	**Get out from linux** – Esc :wq
-	**Share volume from container to container** – 
* Container1 {containername1} with Container2 (containername2)
* Docker run -it –name containername1 myimage /bin/bash ---------- this will create first container 
* Docker run -it –name containername2 –privileged = true –volumes-from containername1 ubuntu /bin/bash
* Now after creating containername2 myvolume is visible whatever you do in one volume, can see from other volume 
-	**By command create volume in container** – docker run -it –name container3 -v /volume2 ubuntu /bin/bash
-	**Check total volume** – docker volume ls 
-	**Docker volume create** – docker volume create <volumename>
-	**Docker volume remove** – docker volume rm <volumename>
-	**Docker volume remove all unused volume** – docker volume prune 
-	**Check information about volume** – docker volume inspect <volumename>
-	**Check information about container** – docker container inspect <containerId>
-	**Docker Componse** -> docker-compose -f {filename, it must be yamil} up
-	**Linux command** 
* Control l – clear window 


## Create Volume in Host and share with Container
* Verify files in /home/ec2-user
* Docker run -it  --name  hostcont -v /home/ec2-user:/{volumename} –privileged=true ubuntu  /bin/bash 
* Above command will create share host volume with container

## What is docker file 
* Dockerfile is basically a file it contains some set of instruction. While write docker file nomenclature is import and it should be ‘Dockerfile’. Dockerfile helps to create docker images automatically 
* Docker Component 
1. FROM – for base image, this command must be on top of the dockerfile 
1. RUN – to execute command, it will create a layer in image 
1. MAINTAINER – Author/owner/description 
1. COPY – copy file from local machine (docker vm) we need to provide source, destination (we cannot download file from internet and any remote repo ) 
1. ADD – similar to copy but it provides feature to download files from internet, also we extract file at docker image side 
1. EXPOSE – to expose port such as port 8080 for tomcat port 80 for nginx etc.
1. WORKER – to set working directory for a container 
1. CMD – execute commands but during container creation 
1. ENTRYPOINT – similar to CDM but it has higher priority over CMD, first command will be executed by entry point only 
1. ENV – environment variable 
1. ARG – 

## Docker Volume – How to share 
* Volume is simple directory inside our container 
* Firstly, we have declare this directory as volume and then share volume 
* Even if we stop container, still we can access volume 
* Volume will be created in one container 
* You can declare a directory as a volume only while creating container 
* You cannot create volume from existing container 
* You can share one volume across any container 
* YOU CAN CREATE VOLUME ONLY AT CREATING CONTAINER 
* VOLUME will not be included when you update an image 
* You can map volume in two ways 
1. Container to container 
1. Host to container 


