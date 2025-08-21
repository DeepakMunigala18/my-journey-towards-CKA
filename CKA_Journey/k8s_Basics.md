# Basics of Kubernetes 
This is the basics of the kubernetes before getting full fledged into the full fledged learning

So.., lets understand concepts, terms which included in the Kubernets .. which can aslo knows as K8s

Before going with the Kubernetes lets understand the below Term :
"Matrix from Hell"

Matrix from hell --> Sounds crazy right... lets dig into it

Assume you are a infrastructure engineer in one of the project XYZ and you four applications in your Tech stach which are NodeJS for frontend, SQLserver for the database, messaging tool like redis and orchestration tool like ansible 
If we install or configure all the above mentioned tools/softwares in one server then (check the below points)
1. We have underlying Operating System, and hardware
2. We have dependenet libraries installed which are being used or supported for such applications. 
3. so , all the above applcations/software are not needed to have compatability towards current OS version i.e., one application may need one version of OS and another applications need another version of OS and same goes with the libraries and dependecies.
4. So we need to check or search for the OS which is compatable for all the applications which are mentioned. 
5. if any updates happend to any of the applications/software then the existing OS may not be compatable with the current updated software 
   example: if have updated reddis to new version but the current os version is not compatable with the updated version then we need to find the OS which is compatable for the updated reddis version, but if we succeeded in finding that, which may leads to non-compatable issues with the other applications... if we think about one application then another application comes up with the issue or non compatable concerns
   Then You (as a infra engineer) will get "frustrated"

   the end term "Frustrated" will define the "Matrix from hell" which we seen in the inital. 

Then in the process of finding an optimal solutions, we came across a system which called as "Containers"

Containers
-----------

Containers (lets say Docker) are almost similar to the Virtual Machines but only difference is in virtual machines we install hypervisor on the top of the Operating system and we create virtual machines where need to install os again and also necessary dependencies and libraries in it. But whereas in docker if we install docker on top of the Operating system , we can create container which usually isolated and independed to each other and they will use the shared OS and kernel in this way , we can run all the applications with minimal usage of the CPU. 

Container Orchestration
------------------------

Managing all the container so that the end user will have the application upend running on their systems. and kubernetes does all that things for us. 
Kubernest has lot of inbuilt services and its features which helps us in orchestrating the containers 

Important aspects of the Kubernetes
1. Pod
2. Replica set
3. Deployment 


1. Pod: Pod is the smallest unit in the , in which we can have the container. we can have single or multiple containers in one pod, but ideal way of storing the container is storing one container in the Pod.

2. Replica set: 
   Basically, main motive of every application is to provide uninterrupted services to its consumers, for that we cant have just one instance of the application, we need to adjust the load or number of applications based on the requests we get from the users, for that we need to have more than one instance of an application , so generate such replications we use the replica set. 

3. Deployment: Deployment is another main important concept of the kubernetes, in which we usually update and roll back the updates in the application so that we can have seamless user experience for the end users. 

example: if we have 10 pods and we want to update them lets say from 1.7 to 1.9.1 
then older appraoch was is to recreate in which we usually destroy all the application instances and we recreate them, with this approach we lost the application for fewer time and end users wont be able to access the application from their end

where is in the rollouts, we destroy and recreate the applcations one by one so that the user can be able to access another instances from their end 



Sample yaml defination file 
===================================


apiVersion: v1 or apps/v1
kind: Pod/ReplicaSet/Deployment
metadata: 
      name: < user_defined name >
      labels :
          1. < anything you needed>
          2. 
          3..... so on..

spec:
    containers:
      name: xxxxxx
      image: xxxxx