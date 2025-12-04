# Welcome to the TrainTicket wiki!

# Overview

The repository contains various versions of the Trainticket microservice system.
The master and ts-error-cleaned branch have no deliberately built-in faults, the remaining branches each
contain a deliberately built-in fault. The master branch and the fault branches
also differ from each other with regard to the underlying tech stack. Most notably:

| Component          | master branch      | fault branches                |
|--------------------|--------------------|-------------------------------|
| Primary framework  | SpringBoot 2.3.12  | SpringBoot 1.5.3              |
| Persistence:       | One MySQL*         | Mostly individual MongoDBs    |
| Service discovery: | Spring Cloud Nacos | No                            |
| End user GUI:      | Yes                | No (just for testing purpose) |
| Admin GUI:         | Yes                | Yes                           |


&ast;The MySQL persistence can be configured s.t. each service has its individual database server. In the experiments we
used one database instance/server for all services.

Kubernetes is used to run the system. We heavily rely on 'InitContainers' to
set up tracing, monitoring and running EvoMaster. Therefore, we need additional
containers besides the containers with the 'production' services. Most of these helper
containers are the same across all branches, hence we only include the files to build
these containers in the master branch. We include branch-specific helper containers in
the respective branches. (See **Build & Push Docker containers** for more info)


## TrainTicket execute / util branch
This branch contains various helper scripts for working with and executing TrainTicket.
If you plan to work with this repository you should consider copying following directories
outside the TrainTicket repository:
* execute_evo_master
* execute_evo_master_tests
* update_files_in_branches
* util


# Set up infrastructure on Windows 11 with Docker Desktop and Minikube

1. Install / Setup WSL2.
   On current versions of Windows 10 / 11 (March 2024) you can use:
```
wsl --install
```

This installs WSL2 and the latest Ubuntu distribution available at the MS-Store. To install different Linux distributions refer to the help page of `wsl --install`.
Add `.wslconfig` in user directory. Add lines:
```
[wsl2]
memory=56GB
```
This tells the WSL to use up to 55GB of RAM. To reload the changes execute:
```
wsl --shutdown
```
WSL documentation suggests to wait for around 10 seconds before starting a distribution again (e.g. by opening a Ubuntu Terminal).

3. Install Docker Desktop
4. In Docker Desktop install / start / enable Kubernetes. In case of [startup errors](https://stackoverflow.com/questions/63312861/docker-desktop-kubernetes-failed-to-start) of Kubernetes go to: Troubleshoot (Bug Icon) -> Clean / Purge data.
5. Install **helm** in Ubuntu by executing the following commands taken from the [helm documentation](https://helm.sh/docs/intro/install/):
```
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
sudo apt-get install apt-transport-https --yes
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

6. In Ubuntu create an imagePullSecret for Kubernetes. This is needed for authentication to a private container registry.
   Exemplary steps to create a imagePullSecret for GitHub:

* Go to your Github account settings and generate a personal access token with **read:packages Download packages from GitHub Package Registry** access. Note: if you also want to push containers, you need to add **write** access too.
* Create a file <token.txt> in the Ubuntu home directory and paste the token.
* Execute the following command:

```
cat ~/token.txt | xargs -0 -I {} kubectl create secret docker-registry <SECRET_NAME> --docker-server=containers.github.com --docker-username=<USERNAME> --docker-email=<YOUR_MAIL> --docker-password={}
```
This creates an imagePullSecret named <SECRET_NAME> with the previously generated token. You probably can use fake data for
docker-username and docker-email. This secret is then used in the Kubernetes .ymls to pull the container images from the
container registry. If you want to avoid editing the provided Kubernetes ymls use the name **conregssch** as <SECRET_NAME>.


To check if your token is correct to some extent, you can try to login to the docker registry with:
```
cat ~/token.txt | docker login containers.github.com -u <USERNAME> --password-stdin
```



## Hints and Troubleshooting

* Avoid executing `wsl --shutdown` while Docker Desktop and especially when Kubernetes is running. Docker and Kubernetes
  run on WSL2. Executing this command probably gives them no time for a clean shutdown. Docker does start again but
  Kubernetes eventually fails to start after trying for a long time. Also, when Docker tries to start Kubernetes there
  is no way to shut down Docker (except by killing all processes in the Taskmanager / and or restarting the machine).
  The usual methods found in the internet to resolve this error are most of the time:
    + Reset the Kubernetes cluster
    + Reset Docker to factory settings
    + Clean/Purge data
    + Stop Docker Desktop, delete `.kube` folder in `<USER>/AppData`, delete `pki` folder in `<USER>/AppData/Local/Docker` (maybe backup both folders before)
    + Reinstalling Docker Desktop

In my case all of these methods had no effect. Ended up with:
1. Uninstall Docker Desktop
2. Delete any remaining files from Docker: delete `.kube` folder in `<USER>/AppData`, delete `<USER>/AppData/Local/Docker`, delete `<USER>/AppData/Roaming/Docker`, delete contents of `<USER>/AppData/Local/Temp` (skip currently used files), delete folder `ProgramData/DockerDesktop`. This resolves the problems most of the time.
   As an alternative, completely reinstalling WSL2 and DockerDesktop (without cleaning up remaining files) also resolved the issue. Followed the steps posted on [superuser.com](https://superuser.com/questions/1619233/completely-reinstall-wsl).
3. Do not forget to recreate the imagePullSecret!

* On Windows WSL2 the virtual file system file of docker can grow quite large. It is a known limitation that it does not reduce its size automatically. There are command line commands to shrink the virtual file system size. Another possibility is to purge WSL2 data via the Docker Desktop GUI. Before purging the data shut down Minikube via Docker Desktop to avoid startup problems.

* Error: CreateContainerConfigError in some pods. Possible causes: helm not installed, rabbitmq missing, secret not created/present



# Cloning, compiling, building, publishing
Use the contents of the python script in util/clone_branches.py from the execute/util branch to generate console commands 
for cloning, compiling the project and building and publishing docker images. 

## Compile Maven projects
You need to have Maven available. Check out your desired branch, go to the root folder and execute:

``mvn -DskipTests=true clean package``

## Build & Push Docker containers
Prerequisite: Compiled Maven projects
`./script/publish-docker-images.sh  containers.github.scch.at/contest/trainticket <BRANCH_NAME>`

**NOTE:** Building the docker containers is possible without modification of the scripts. However, this command will fail 
while pushing the containers because the given container registry is private. The containers should still be available locally.
for the deployment to work, one has to adapt the image pull policy in the ``otel_deploy.yaml`` from ``imagePullPolicy: Always`` 
to ``imagePullPolicy: Never``. With this, Kubernetes tries to search the container locally only. 

**This applies to all containers that have to be built.**


### Production containers

Prerequisite: Compiled Maven projects

``./script/publish-docker-images.sh containers.github.scch.at/contest/trainticket <BRANCH_NAME>``


### Helper containers

**NOTE**: Previous note also applies here. Most of these containers / Dockerfiles are located in the main branch under the respective folders.

#### EvoMaster
* Located in ``main`` branch

Includes a slightly customised version of EvoMaster (release 2.0.0) and the unmodified EvoMaster Java Client (release
2.0.0).

#### JavaxServlet
* Located in ``main`` branch

Includes the javax.servlet-api4.0.1.jar required for our custom OTEL agent.

#### mongorestore
* Located in ``main`` branch

Includes the 'mongorestore' binary from the package 'mongodb-database-tools-debian11-x86_64-100.9.4'.
Required to restore the initial state of the mongoDBs during test generation with EvoMaster.

#### OTEL

##### otel_agent
* Located in ``main`` branch

Our customised OTEL agent for instrumenting the production services.

##### otel_collector
* Located in ``main`` branch

A simple Java program acting as a target for the traces collected by the otel agents.

#### microservicecontroller
* Located in ``main`` branch

A wrapper program, which can start and stop a production service with and without EvoMaster client and which also starts
EvoMaster to generate tests. Has to be built with maven before the container can be built. 

#### PersistenceInit
* Located in each branch

Includes dumps from the persistence to enable resetting to the initial state. Specific for each branch.


## Start Trainticket with EvoMaster
1. Have Docker and Kubernetes setup -> see Wiki of this repository
2. Download / clone your preferred version of Trainticket into a ( WSL2) Linux distribution
3. Pull the following containers to ensure they exist (Background: There was/exists a problem with the private Github
   container registry that prevents the download of external container dependencies)
```   
docker pull openresty/openresty:trusty
docker pull openjdk:8-jdk
docker pull python:3
docker pull node
docker pull mrrm/web.go
docker pull alpine:3.14
docker pull openjdk:8-jre
   ```
4. cd into root folder of the repo and start Trainticket with
   ``
   ./hack/deploy/deploy.sh default "--with-otel --with-monitoring"
   ``

5. Wait around 3 minutes. You can check the status with ``kubectl get pods``.
6. Start the production Java services with the Python script ``start_all.py``. Or start generating tests with EvoMaster
   by executing the Python script ``run_evo_master_test_generator.py``.
7. Wait again for around 3 minutes.
8. You can reach the endpoints of the individual services on different ports on localhost. The mappings of ports to services
   are hardcoded. They are defined in the Python script ``service_availability.py``.
9. stop Trainticket with
   ``
   ./hack/deploy/specific-reset.sh default "--with-otel --with-monitoring"
   ``

### Endpoints
* http://localhost:32677/  : GUI of Trainticket
* http://localhost:32677/adminlogin.html  : Admin GUI of Trainticket
* http://localhost:30003/  : Prometheus
* http://localhost:32688/  : Jaeger
* http://localhost:300XX/swagger-ui.html : Swagger definition of the production service (takes some time to load)
* http://localhost:303XX/swagger-ui.html : Prometheus endpoint of the production service (fast)
* http://localhost:306XX/swagger-ui.html : Swagger definition of the microservice controller
