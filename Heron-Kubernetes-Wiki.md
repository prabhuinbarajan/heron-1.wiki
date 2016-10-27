# Heron / Kubernetes Scheduler Integration Proposal


Motivation:
* Heron supports a few schedulers at the time of this writing. - 
* Aurora
* Local
* YARN/REEF
* Slurm


The goal of this proposal is to support kubernetes and potentially other docker based runtimes - (docker swarm , openshift ) as a scheduling framework. It is possible that each of the docker based container orchestration mechanisms may end up being in their own schedulers. However, given the shared characteristics of all docker run times , such as the need for a common registry - we need to consider this using design.






## Heron Architecture Background:
* The heron client starts a Launcher
* uploads the topology to a shared datastore.  
* Submits the topology to a process called the scheduler.  This could be done through an service call or launched in the same instance
* The scheduler in turn launches a long running process which is the topology master which coordinates with ZooKeeper , registers itself for discovery, and creates a physical plan that it distributes to all the other 


## Design

### Top Level Stories
* Scheduler Configuration
* Launcher -
* Uploader 
* Scheduler (i.e - scheduler, controller ) 
* Side Car Containers : zookeeper
* Setup / Prerequisites
* Access Control / Security
* Test Environment




### Scheduler Configuration

	#scheduler class for distributing the topology for execution
	heron.class.scheduler: com.twitter.heron.scheduler.kubernetes.KubernetesScheduler
	# launcher class for submitting and launching the topology
	heron.class.launcher:  com.twitter.heron.scheduler.kubernetes.KubernetesLauncher

	# working directory for the topologies
	# location of java - pick it up from shell environment
	heron.directory.sandbox.java.home: ${JAVA_HOME}


	# The URI of Mesos Master
	heron.kubernetes.master.uri: "127.0.0.1:8080/api/v1"
	# The maximum time in milliseconds waiting for registering with kube framework
	heron.kubernetes.framework.staging.timeout.ms:  2000
	# The maximum time in milliseconds waiting for kubernetes Scheduler Driver to complete stop()
	heron.kubernetes.scheduler.driver.stop.timeout.ms:  5000
	# kubernetes namespace into which the containers should be launched.
	heron.kubernetes.namespace:  "heron"
	# base image for heron core
	heron.core.image:  “gcr.io/heron/heron-core:v0.14.1”
	# location of the core package
	heron.package.core.uri:  file://${HOME}/.heron/dist/heron-core.tar.gz



### 2. Launcher
See : #{heron.class.launcher}
This initializes the scheduler class 
Discussion Points:
Could we use the generic launcher or we need a kubernetes specific launcher?


### 3. Uploader : What is the common datastore for a kubernetes cluster?
See #{heron.scheduler.kubernetes.scheduler.working.directory}


	Option 1 : Tying it to a google cloud storage or S3  - but will be provider specific.  
		Suggestion: s3 compatilble opensrc project such as https://www.minio.io/
	Ref : https://github.com/twitter/heron/pull/1374

         Option 2  : Setup a host directory on all the nodes on the cluster and mount it as a volume so it becomes.
            Note: team decided to pursue option 1


What permissions should the launcher have in order to access this directory ?  how will the credentials for this be managed?




### 4. Scheduler
	See #{heron.class.scheduler}
The responsibility of the scheduler within heron framework is to manage a topology within a heron cluster. The management responsibility for the scheduler covers the following:


* Schedule a topology for launch
* Restarting a topology for launch
* Killing  a running topology 


	Typically, this delegates the specifics to a controller class, in which case, we will have a kube-controller

        4a. KubeController:
		Support : 
			Submit , restart, kill
		Options:
                    1) Via kubectl exec “ on specific pods” 
                    2) API calls 
                    3) Native kubernetes client SDK’s


### 5. Side Car Containers : zookeeper, S3
	Would Standard Zookeeper image to create a zookeeper ensemble  do  or any special requirements?
	http://iocanel.blogspot.com/2014/10/zookeeper-on-kubernetes.html
	Any other side cars? - s3 datastore




### 6. Setup / Prerequisites
	Kubernetes manifest files to bring the cluster up in the right space , running the right heron image?


	It appears that there are two distinct configuration of pods for the kubernetes cluster:
 The heron containers, that are predefined number of instances running stream manager , heron instances, and metrics manager. This is running the same heron-core binary, but with the below configuration. This will be preset and is already available before the scheduler starts.
		
       Topology master:
        This is launched by the scheduler. This is the same image of heron-core, but started with only the topology master, metrics manager and tscheduler. 



### 7. Access Control / Security
	How to secure this cluster? , still allow launchers to talk to the minions and upload topologies? Networking between pods?


### 8. Test Environment
	How to test this end to end? Outside of unit tests, we need an integration test environment?
	Suggestion: step 1 - Minikube,


### 9. How will this be upgraded to future releases of Heron?
	Upgrade strategy


## User Stories:


Heron Schedulers can be implemented either as stateless (i.e - client side)  or stateful (server side). The implementation choice really depends on the following considerations:
The technical capabilities of the underlying cluster management platform (api enabled)
Cluster Manager’s authentication and authorization model (so as to prevent rogue schedulers from taking down the entire system).
Cluster Manager’s Resource management strategy




At the point of writing this document, the security model of kubernetes hasn’t evolved to allow fine grained resource control by allowing quota restrictions at user account levels.  The quota restrictions are applied at  kubernetes namespace level. http://kubernetes.io/docs/admin/resourcequota/


This presents a challenge where topology/user specific scheduler is able to request arbitrary number of containers without constraints limiting. Regardless of whether a scheduler uses a system account or a named user account, the limitation. There are coarse grained controls that will allow an administrator to specify per container limits, but the aggregate number of containers requested by the scheduler does not have a limit. 


From an architecture point of view: the favored method is server side - since we want to move towards auto scaling model for all the schedulers. We are thinking about doing the same for Aurora as well.


Solving this issue is outside the scope of this iteration, so we will acknowledge this issue, and pursue a solution with the kubernetes community.  For the moment the direction is a server side scheduler 
  
General Acceptance Criteria: 
Follow Kubernetes Testing methodology for unit , integration and e2e - https://github.com/kubernetes/kubernetes/blob/master/docs/devel/testing.md
Heron Code style and Bazel build architecture
where should the heron images for story #1 be published (docker hub?)


### Stories:


#1448
	Dockerize Heron Release - as a Heron developer , I would like to containerize Heron Release so that it can be launched as a docker container with a configurable set of services  - 
	Should be able to launch heron core  as a docker container with parameters that will specify supporting services needed to be launched by the executor
	Ex heron container instance: 
	docker run -it <heron-release-image> <topology-specific-docker-container-name> --link zk:zookeeper -e heron.stream_manager=true -e heron.metrics_manager=true
			    Ii.  heron scheduler + tmaster instance : 
	docker run -it <heron-release-image> <topology-specific-docker-container-name> --link zk:zookeeper -e heron.scheduler=true -e heron.tmaster=true heron.metrics_manager=true -e topology_parameters=.....
	  	Note: we can build this image using bazel which has docker rules to build images

#1449
     2. Prepare Heron Side car containers: 
Zookeeper - with appropriate distro’s with HA:  ex: Zookeeper 
	docker run -it heron-certified-zookeeper-image
      B.  S3 compatible data store. 
      C.  heron-tracker and heron-ui processes
       D. Stretch goal : Heron provides a Graphite metric sink also. We have found it to be very useful. Should Graphite container be added as a stretch goal? See:http://twitter.github.io/heron/docs/operators/observability/graphite/
#1450
     3. Create kubernetes artifacts to launch the docker instances as deployable units in kubernetes with 
Enable service discovery 
package heron tmaster instance , and heron container instances as kubernetes deployment resources.  Support both declarative (i.e - yaml or json based) or imperative (kubectl commands)
The service discovery should be enable tmaster , zookeeper, and container instances should be able to discover each other

#1451
     3. Create Kubernetes Launcher : 
	Upload topology
	Launch kubernetes scheduler instance using declarative or imperative modes for the particular topology
	Detailed low level design for this will follow
#1452
	    4.  Create Kubernetes scheduler:
		Support following operations:
		Schedule a topology for launch
		Restarting a topology for launch
		Killing  a running topology
		Detailed low level design for this will follow




#1453
     5.  Kubernetes Log management : aggregate the logs from the spouts and bolts and organize it by topology?


