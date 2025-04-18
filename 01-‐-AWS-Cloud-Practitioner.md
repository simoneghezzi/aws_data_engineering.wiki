Cloud is the on-demand delivery of IT services with a pay-as-you-go pricing.
- The on-demand part means you can scale up or down as you please, so convenience when you cannot predict IT needs. Gives flexibility to scale. 
Obviously, the stable, boring part is cheaper on premises, especially heavy workload (on data and/or compute) and stable.
- The IT services part, focus is on time-consuming tasks, low added value.
- In AWS, everything is an API call. So you interact with AWS always via API.

The cloud gives you automation, of processes, of hardware and software maintenance; it saves human effort, reduces complexity for people; especially useful for high maintenance/low value-added processes. If not too complex to manage and a lot of powerful hardware (CPU/storage) needed, then on-prem is probably better.

Cloud services basics cover:
- Compute (EC2 – Elastic Compute Cloud)
- Storage
- Network security

This later evolved into more complex services such as:
- Serverless
- Blockchain
- AI
- Robot development platforms
- Video production
- Orbital satellites to rent per minute.
- Etc.
  
### Amazon EC2
  

Benefits:
- Ready to use
- Scale up or down within minutes, i.e. add/remove VMs (horizontal scaling = scale out) or make them smaller or larger i.e. RAM, CPU, HDD, network bandwidth (vertical scaling = scale up).
- This scaling can also be set to be automatic (Amazon auto-scaling).

EC2 runs on a virtualization technology called multitenancy: you share a server with other users, your provisioned **instance = virtual machine** shares the server with other virtual machines.

The **hypervisor** coordinates resources among virtual machines and isolates them from each other.

- OS: Windows or Linux
- Networking: public/private, which type of requests are accepted, etc.
- Type of instances: 
    - 
    - General purpose
        - Balanced machine
        - Web servers, code repositories
    - Compute optimized
        - Batch processing
        - Gaming servers, high performance computing, scientific modeling
    - Memory optimized
        - high-performance databases
    - Accelerated memory
        - Graphic processing
    - Storage optimized
        - DWH


Pricing models play between variable and fixed costs:
- On demand: only pay per minute, hour, etc.
- Savings plans, commitment of minimum spend per day (dollars per hour) for 1 or 3 years.
- Reserved instances: for predictable workloads, 1 or 3 years commitment
- Spot instances: spare computing capacity, i.e. you use what others don’t use in their instances. You need to accept that Amazon can claim back this capacity with a 2-minute warning, during which you need to save and close your work, until the capacity becomes available again. Suited for batch workloads that can be interrupted.
- Dedicated hosts: the machine is only for you.


Amazon offers a **load balancer** called ELB (Elastic Load Balancer) that essentially acts as a front-end URL and manages the workload across the backend instances automatically.  
Does not create and delete instances based on the workload, but it slows down requests so that each machine only receives as many requests as it can handle.

Another service is AWS SQS (Simple Queue Service): **messaging/queuing**, like Kafka, but for communication between applications. 
- SQS (simple queue service) = the message broker, scales automatically, used then the message goes to one machine only.
- SNS (simple notification service) = publisher/subscriber model, used when the message is broadcasted = sent to multiple machines


**Loosely coupled architecture**  
Here applications or services communicate to each other like in every process. The original way is tightly coupled architecture, where communications happen directly. If one application fails, the requests would be lost. Tightly coupled architectures are also called monolithic.  

![image](https://github.com/user-attachments/assets/6c8984d5-e33f-4cf8-9727-ad6425f39697)

  
In a loosely coupled architecture, there is a message broker in between that buffers requests, so it tolerates failures better. Loosely coupled architectures are the preferred choice for microservices. If one component fails, it doesn’t impact other components. The additional component of microservices is that each step is independent from the others and is normally triggered by an event; so when one microservice, i.e. ingestion from some data source, fails, the others will wait.  
  
Until now, you still must set up and manage your instances, update them when new os updates come out, set up scaling rules, etc.
One step forward in automation is **serverless**, where you cannot even see or access the underlying instances that manage your application. You focus on your applications and all the rest is taken care of. On AWS, this is **AWS Lambda**.  
With Lambda, you put your code into a so-called lambda function (the serverless box); then you configure a trigger for your code to run, and then lambda does everything else, until the code can run for less than 15 minutes, so i.e. no long batch processes like ETL or deep learning training, but smaller requests.  
  
Instead, if you use **containers**, Amazon offers 2 (Docker) container orchestration tools, one based on Amazon orchestration, ECS (Elastic container service), one based on Kubernetes (EKS). For both options you can choose to run them on EC2 or on serverless. In this case, the serverless is not called AWS Lambda, but AWS Fargate, which does the same, serverless.  
  
![image](https://github.com/user-attachments/assets/eb2dffa1-b802-4d08-8358-ae033e854b50)  
  
**Availability zones**  
  
AWS cloud is redundant and has several data centers in every region, with the goal to achieve high availability without the data leaving that region (compliance).
If you can be flexible with regions, you want the data center to be the closest possible to your users (proximity).  
Moreover, some features are available only in some regions, and pricing is different in different regions, depending on costs related to that region.  
A region is usually a state or a region within a state (i.e. north California, Switzerland, etc.). **In every region, there are multiple data centers, called Availability Zones (AZ)**; each availability zone is one or a group of data centers located next to each other. Each availability zone is built at least 10 miles far from the closest next availability zone, so that if a natural disaster hits one zone, the others should be safe. It is a fully isolated portion of the AWS global infrastructure.  
AWS does not automatically run your EC2 instances in multiple zones, you must manage this on your own, i.e. running 2+ instances in different AZs. Instead, some amazon services like the previously discussed load balancer, run at regional level, across availability zones.  
  
**Caching**

When your data center is not next to your customers, you can use caching, delivered through Content Delivery Networks (CDN). They are commonly used, Netflix is maybe the most famous example, they used ISPs (Internet service providers) as CDNs. Amazon’s CDN is called Amazon Cloud Front. The caching sites are called Edge locations and are independent from AZs or Regions. i.e. one data center in a region can deliver to different edge locations around the world.  
These edge locations also provide DNS service (Amazon Route 53) and can be installed on the customer premises (Amazon Outposts).  
  
**Provisioning AWS services**  
  
As mentioned, in AWS everything is an API call.  
Interfaces can be:
    - AWS management console
        - Easier, intuitive, for learning
        - Very manual intensive, easy to make mistakes

    - AWS CLI (command line interface)
        - For repetitive tasks, routine tasks

    - AWS SDKs (software development kits)
        - To access AWS directly from programming languages, i.e. Python in VS code.

    - Other tools:
        - Amazon Elastic Beanstalk
            - Allows to configure a full EC2 package in the same command, i.e. EC2 instances, scaling, load balancer etc.
            - Like a grouper of several commands to create an EC2 instance in one command.
        - AWS Cloud Formation
            - Infrastructure as a service, you can set up the full cloud in one command, i.e. not only for EC2 but also storage, databases, analytics, ML, etc.

            - JSON / YAML to ask what you want, and AWS deals with the details.









