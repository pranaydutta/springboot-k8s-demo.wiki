https://jhooq.com/aws-kubernetes-jenkins-pipeline/

You need the following in order to run the eksctl command

Name of the cluster : –name jhooq-test-cluster
Version of Kubernetes : –version 1.17
Region : –name eu-central-1
Nodegroup name/worker nodes : worker-nodes
Node Type : t2.micro
Number of nodes: -nodes 2
Here is the eksctl command -

eksctl create cluster --name jhooq-test-cluster --version 1.17 --region eu-central-1 --nodegroup-name worker-nodes --node-type t2.micro --nodes 2
(*Note - Be patient with the above command because it may take 20-30 minutes to complete)

For me it almost took 20 minutes, here are the timestamps






10.1 Verify the EKS kubernetes cluster from AWS
You can go back to your AWS dashboard and look for Elastic Kubernetes Service -> Clusters



Click on the Cluster Name to verify the worker nodes -




11. Add Docker and GitHub Credentials into Jenkins
As we know Kubernetes is a container orchestration tool and container management we are using docker.

(In case if you haven’t set up Docker Hub Account then please create a DockerHub Account because we are gonna need it.)

Alright so if you are reading this line then I am assuming you have a DockerHub Account and GitHub Account.

Here is the link of GitHub Repository for this project

11.1 Setup Docker Hub Secret Text in Jenkins
You can set the docker credentials by going into -

Goto -> Jenkins -> Manage Jenkins -> Manage Credentials -> Stored scoped to jenkins -> global -> Add Credentials



11.2 Setup GitHub Username and password into Jenkins
Now we add one more username and password for GitHub.

Goto -> Jenkins -> Manage Jenkins -> Manage Credentials -> Stored scoped to jenkins -> global -> Add Credentials




12. Add jenkins stages
Okay, now we can start writing out the Jenkins pipeline for deploying the Spring Boot Application into the Kubernetes Cluster.

12.1 Jenkins stage-1 : Checkout the GitHub Repository
Add the following Jenkins script for checking out the GitHub Repository -

     stage("Git Clone"){

        git credentialsId: 'GIT_HUB_CREDENTIALS', url: 'https://github.com/rahulwagh/k8s-jenkins-aws'
    }
BASH

12.2 Jenkins stage-2 : Gradle compilation and build
Now after checking out the repository let compile and build the application using Gradle

stage('Gradle Build') {
    sh './gradlew build'
}

12.3 Jenkins stage-3 : Create Docker Container and push to Docker Hub
After successful compilation and build let’s create a Docker image and push to the docker hub

stage("Docker build"){
    sh 'docker version'
    sh 'docker build -t jhooq-docker-demo .'
    sh 'docker image list'
    sh 'docker tag jhooq-docker-demo rahulwagh17/jhooq-docker-demo:jhooq-docker-demo'
}

stage("Push Image to Docker Hub"){
        sh 'docker push  rahulwagh17/jhooq-docker-demo:jhooq-docker-demo'
}

12.4 Jenkins stage-4 : Kubernetes deployment
Finally, do the Kubernetes deployment

stage("kubernetes deployment"){
  sh 'kubectl apply -f k8s-spring-boot-deployment.yml'
}
BASH
Here is the complete final script for Jenkins pipeline -

node {

    stage("Git Clone"){

        git credentialsId: 'GIT_HUB_CREDENTIALS', url: 'https://github.com/rahulwagh/k8s-jenkins-aws'
    }

     stage('Gradle Build') {

       sh './gradlew build'

    }

    stage("Docker build"){
        sh 'docker version'
        sh 'docker build -t jhooq-docker-demo .'
        sh 'docker image list'
        sh 'docker tag jhooq-docker-demo rahulwagh17/jhooq-docker-demo:jhooq-docker-demo'
    }

    withCredentials([string(credentialsId: 'DOCKER_HUB_PASSWORD', variable: 'PASSWORD')]) {
        sh 'docker login -u rahulwagh17 -p $PASSWORD'
    }

    stage("Push Image to Docker Hub"){
        sh 'docker push  rahulwagh17/jhooq-docker-demo:jhooq-docker-demo'
    }
    
    stage("kubernetes deployment"){
        sh 'kubectl apply -f k8s-spring-boot-deployment.yml'
    }
} 

13. Build, deploy and test CI/CD pipeline
Create new Pipeline: Goto Jenkins Dashboard or Jenkins home page click on New Item



Pipeline Name: Now enter Jenkins pipeline name and select Pipeline



Add pipeline script: Goto -> Configure and then pipeline section.

Copy the Jenkins script from Step 12 and paste it there.



Build and Run Pipeline: Now goto pipeline and click on build now



Verify the build status:




Verify using kubectl commands
You can also verify the Kubernetes deployment and service with kubectl command .e.g kubectl get deployments, kubectl get service





You can access the rest end point from browser using the EXTERNAL-IP address



I hope you enjoyed this article. For other devops topic like Terraform, Helm Chart you can check the category and my YouTube Channel


Learn more On Kubernetes -

Setup kubernetes on Ubuntu
Setup Kubernetes on CentOs
Setup HA Kubernetes Cluster with Kubespray
Setup HA Kubernetes with Minikube
Setup Kubernetes Dashboard for local kubernetes cluster
Setup Kubernetes Dashboard On GCP(Google Cloud Platform)
How to use Persistent Volume and Persistent Volume Claims in Kubernetes
Deploy Spring Boot Microservice on local Kubernetes cluster
Deploy Spring Boot Microservice on Cloud Platform(GCP)
Setting up Ingress controller NGINX along with HAproxy inside Kubernetes cluster
CI/CD Kubernetes | Setting up CI/CD Jenkins pipeline for kubernetes
kubectl export YAML | Get YAML for deployed kubernetes resources(service, deployment, PV, PVC….)
How to setup kubernetes jenkins pipeline on AWS?
Implementing Kubernetes liveness, Readiness and Startup probes with Spring Boot Microservice Application?
How to fix kubernetes pods getting recreated?
How to delete all kubernetes PODS?
How to use Kubernetes secrets?
Share kubernetes secrets between namespaces?
How to Delete PV(Persistent Volume) and PVC(Persistent Volume Claim) stuck in terminating state?
Delete Kubernetes POD stuck in terminating state?