# Container Orchestration Curiosity Report - Kubernetes (K8s)

## Overview and Description

One of my coworkers brought up how at his previously company, they hosted their stack using Kubernetes as a container orchestration system. I had never heard the term Kubernetes before, but it sounded really cool, so it really interested me to learn about it an how it differs from other container orcehstration tools. Here is my formulation of the problem that Container Orchestration poses: How do I deploy, manage, and scale instances of running containers used to run an application? The problem of container orchestration also assumes that we are capable of packaging instances of our appliations in simple, self-contained, deployable units, often represented as a Docker (ie OCI) Image.

For a simple application, you might simply pay a cloud service provider (like AWS or Azure) to rent one of their virtual machines and simply run your underlying containers on that virtual machine. However, even in that simple example, how will you manage the complexity of the deployment when you application needs more instances to support a worldwide customer base? How will you handle how the containers are launched not only within a single machine but across different machines? How can you simply configure the number of containers that will run on a single virtual machine? How can you make your system elastic so that it can scale up when demand is high and scale down when demand is low? How can you assess the health of not only individual containers, but of system subsegments and the system as a whole? How can you make sure that your system responds appropriatly when it is in an unhealthy state so that it can get back into a healthly one again? How can you orchestrate the networking aspects of your system so that it performs and is accesible to the outside word and to the internal systems that it needs to communicate with?

These are some of the questions that contianer orchestration systems like Kubernetes try to provide solutions to. There's a lot here, and Kubernetes is a massive topic, so I wont be able to dive into every feature that Kubernetes provides. Instead, I'll dive deep into its main solution: Container Management, or simply the act of deploying your containers and managing them as they run. In class, we used ECS Fargate to orchestrate our container deployments, so my focus will be taking a look at what additional feature K8s has to offer and how they differ.

## My Research

I read the overview docs from the official kubernetes documentation resource: https://kubernetes.io/docs/concepts/overview/.
I also read the cluster architecture docs https://kubernetes.io/docs/concepts/architecture/

One thing that actually surprised me is that kubernetes does NOT support dockerd (ie docker daemon) as a container runtime. Instead it supports other runtimes like containerd and CRI-O.

Kubernetes is effectively a state management system. Instead of writing the prodecural code to orchestrate your containers, you instead declaratively describe your desired state of the system (similar to ECS actually), give kubernetes the necesssary tools and credentials to change that state, and let k8s made the system state look like your desired state. The central abstraction is the idea of a kubernetes **object** (generic name I know).

Objects in k8s have an associated spec, which is their desired state, and a status, which is their current state in the system. The **Kubernetes Control Plane** is the brain of a kubernetes operation that operates a single **Cluster**, which is effectively the control plane plus a bunch of nodes. The control plane operates an api server that you can use to modify the desired state and actual state of the cluster. Here are the key objects types:

- Node. This represents a thing that can run pods in your cluster. This could be a physical machine, virtual machine, or other abstraction.
- Pod. This represents a single workload that can be run on a node. This could be a single container or a group of containers.
- Deployment. This represents a deployment of replica sets. You can configure how many replicas the deployment should run and k8s handles it.

These objects can be modified during runtime in response to certain events. For example, you could modify the replicas attributes of a Deployment object as a way of scaling your system up in response to increased CPU utilization due to increased network traffic.

Controllers are components of the control plane that is responsible for reconciling the actual state with the desired state. For example, the controller associated with a deployment will ensure that there are enough pod objects to meet its replica requirement. If replicas = 3 but there are only 2 pods in that deployment, it will add an additional one.

## Current State of the Art

The current state of the art for companies that run workloads using kubernetes is quite depenedent on the goals of the company. For example, a company that's trying to implement a cloud computing platform (ie, AWS, Google, Azure) might manage kubernetes themselves and use it to orchestrate the containers of their own customers on their own hardware in their own data centers. It would be extremely odd for a cloud service provider to implement its services using another cloud service provider, although I suppose it could be done. You could conceivably use this to implement a serverless compute platform like ECS fargate or AWS Lambda. Becuase Kubernetes operates on high level concepts, Pods and Nodes are very flexible and can be provisioned to run on a dedicated Cloud Service Provider's platform or on any platform that conforms to the necessary K8s interface.

In contrast, if the company is simply interested in running an application, they should probably first consider whether K8s is worth the operational complexity and if they should just go with a more simple cloud managed container orchestration service like AWS ECS Fargate (which we did in this class) and combine that will other load balancing and networking services. If they determine that its worth it, the state of the art cloud native solution is to go with a managed kubernetes service cloud solution like AWS EKS (Elastic Kubernetes Service https://aws.amazon.com/eks/) or Azure AKS (Azure Kubernetes Service). I'm sure that the other CSPs like Google and Oracle probably have their own managed K8s services that they offer. These services host the Kubernetes Control Plane for you on their own infrastructure and often provide you with easy integrations for using their own infrastructure to run workloads. This is the solution that I would probably reach for if I was looking to run production workloads with K8s.

A 2023 survery also showeds that most (around 73%) cloud based clusters are hosting using a managed kubernetes cloud service (like EKS) instead of self managing: https://www.dynatrace.com/news/blog/kubernetes-in-the-wild-2023/.

## Experiment

I decided to set up a "Hello World" style kubernetes cluster on my local machine to better see how everything works. My distribution of Docker Desktop has an easy way to create kubernetes clusters. It also comes with kubectl (the standard k8s command line interface), so I went ahead and used that. kubernetes/hello.yaml has my declarative configuration for the deployment, which declares three replicates of containers of the nginx:1.27-alpine image. This image is a simple one that the k8s tutorial documentation used.

[hello.yaml](kubernetes/hello.yaml)

In the Docker Desktop UI, I provisioned a K8s cluster with 3 nodes capable of running the 3 replicates. I then used the kubectl apply command to apply the changes (ie, the deployment, service, and replicate set) to the k8s cluster:

```powershell
kubectl config current-context
kubectl get nodes
kubectl apply -f .\kubernetes\hello.yaml
kubectl get deploy,rs,pods -o wide
```

![k8s application](kubernetes/k8s-setup.png)

I then opened up a shell in the cluster by running an interactive pod and did a curl request to http://hello-world. This should work becuase the internal DNS for the cluster makes hello-world point to the pods. This is what we configured in the Service part of hello.yaml

```powershell
kubectl run client --rm -it --restart=Never --image=curlimages/curl -- sh
```

```sh
curl http://hello-world
exit
```

![curl call](kubernetes/k8s-internal-request.png)

After that, I used the port forwarding feature to forward local port 8080 of my machine to port 80 of the kubernetes cluster. This then allowed by to view it from the browser.

```powershell
kubectl port-forward service/hello-world 8080:80
```

![port forward](kubernetes/k8s-port-forward.png)

![nginx in browser](kubernetes/welcome-to-nginx.png)

At this point, I wanted to test how the system would react to me manually destroying one of the pods in the cluster. In theory, the deployment controller should make sure to add another pod so that it keeps 3 replicates. I used kubectl to delete one of the pods and then check to see if the controller would recreate it.

```powershell
kubectl get pods
kubectl delete pod <pod-name>
kubectl get pods
```

![pod deletion test](kubernetes/k8s-delete-pod-test.png)

It worked! It worked so well that before I could even run the command, the new pod had already been provisioned 3 seconds ago. The controller appears to have done its job. The cool thing about this is that if containers crash for some reason or theres a reliability issue with a certain node, the controller can figure that out and provision enough pods to keep everything running.

Then, I experiemented with changing the number of replicates to 1 and applying the changes. It worked flawlessly!

```powershell
kubectl apply -f .\kubernetes\hello.yaml
kubectl get deploy,pods,rs
```

![decrease replicates](kubernetes/k8s-decrease-pods.png)

## What I learned

I learned that Kubernetes is a very viable tool for container orchestration. The model is extensible enough that you can do a lot with it, but with that comes a lot of operational complexity. I would argue that kubernetes is probably a more powerful and flexible container orchestrator that ECS fargate, but the truth is that they both have different trade offs. I think that ECS fargate is great if you dont need as much fine grained control over the specifics over how your containers are running. If all you care about is THAT your containers run and want to use a CSP to do just that, then running ECS with load balancers and auto scaling groups seem perfectly reasonable to achieve this.

However, if you want to dive deep into how your containers are actually orchestrated, k8s is a great tool for that. Another use case that I thought of for K8s is if you need a centralized orchestration system that is more platform agnostic. For example, if your company has a cross-cloud stack with containers that are intended to run on a mix of infrastructure from different cloud service providers and self hosted on-prem hardware, k8s seems like a pretty elegant solution for that. One reason why a compnay mind find themselves in a situation like this is if different customers have different requirements for where specific things are supposed to be hosted. There was a company that I spoke with at the BYU career fair that had a similar constraint, so I wonder if they have considered using k8s to solve that. The platform-agnostic nature of k8s and its extensibility (eg. custom resource definitions) make it a great tools for doing this kind of thing.

In summary, the container orchestration tool you use should carefully balance cost, operational complexity, and extensibility. All these tradeoffs should be evaluated in the context of what the business requirements actually are.