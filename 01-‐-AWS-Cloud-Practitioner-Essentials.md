Below are my notes taken from the course [AWS Cloud Practitioner Essentials](https://www.coursera.org/learn/aws-cloud-practitioner-essentials) on Coursera.  
  
***
  
Cloud is the on-demand delivery of IT services with a pay-as-you-go pricing.
- The on-demand part means you can **scale up or down** as you please, so convenience when you cannot predict IT needs. Gives flexibility to scale. 
Obviously, the stable, boring part is cheaper on premises, especially heavy workload (on data and/or compute) and stable.
- The IT services part, focus is on **time-consuming, low added value tasks**.  
  
**In AWS, everything is an API call**. So you interact with AWS always via API.  
The cloud gives you automation, of processes, of hardware and software maintenance; it saves human effort, reduces complexity for people; especially useful for high maintenance/low value-added processes. If not too complex to manage and a lot of powerful hardware (CPU/storage) needed, then on-prem is probably better.

Cloud services basics cover:
- Compute (EC2 – Elastic Compute Cloud)
- Storage
- Network security

This later evolved into more complex services such as serverless, blockchain, AI, robot development platforms, video production, all the way to orbital satellites to rent per minute.
  
### Amazon EC2
  
Benefits:
- Ready to use
- Scale up or down within minutes, i.e.
    - add/remove VMs (**horizontal scaling** = scale out)
    - make them smaller or larger i.e. RAM, CPU, HDD, network bandwidth (**vertical scaling** = scale up).
- This scaling can also be set to be automatic (Amazon auto-scaling).

EC2 runs on a virtualization technology called multitenancy: **you share a server with other users**, your provisioned **instance = virtual machine** shares the server with other virtual machines.

The **hypervisor** coordinates resources among virtual machines and isolates them from each other.

- OS: Windows or Linux
- Networking: public/private, which type of requests are accepted, etc.
- Type of instances: 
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

When your data center is not next to your customers, you can use caching, delivered through _Content Delivery Networks_ (CDN). They are commonly used, Netflix is maybe the most famous example, they used ISPs (Internet service providers) as CDNs. Amazon’s CDN is called _Amazon Cloud Front_. The caching sites are called Edge locations and are independent from AZs or Regions. i.e. one data center in a region can deliver to different edge locations around the world.  
These edge locations also provide DNS service (_Amazon Route 53_) and can be installed on the customer premises (_Amazon Outposts_).  
  
***
  
### Provisioning AWS services  
As mentioned, in AWS everything is an API call.  
Interfaces can be:
- **AWS management console**  
    - Easier, intuitive, for learning
    - Very manual intensive, easy to make mistakes

- **AWS CLI (command line interface)**
    - For repetitive tasks, routine tasks

- **AWS SDKs (software development kits)**
    - To access AWS directly from programming languages, i.e. Python in VS code.
    - i.e. boto3 for Python

- Other tools:
    - Amazon Elastic Beanstalk
        - Allows to configure a full EC2 package in the same command, i.e. EC2 instances, scaling, load balancer etc.
        - Like a grouper of several commands to create an EC2 instance in one command.
    - AWS Cloud Formation
        - Infrastructure as a service, you can set up the full cloud in one command, i.e. not only for EC2 but also storage, databases, analytics, ML, etc.
        - JSON / YAML to ask what you want, and AWS deals with the details.
    - AWS Cloud Development Kit (CDK): 
        - allows you to define infrastructure using familiar programming languages like TypeScript, Python, Java, C#, or Go.
        - With just **20 lines of code**, it generates CloudFormation templates that would otherwise require thousands of lines of JSON
  
***  
  
### Networking  
  
All EC2 instances, ELB, Aurora, Redshift must be inside a **Virtual Private Cloud** (VPC).
In contrast, services like S3, DynamoDB, Lambda and SNS don't need a VPC.
Each resource in the VPC is contained into a **Subnet** with its own IP address; you can put more resources in the same subnet; each subnet can be open to the Internet or private.  
   
In your business, you might have a front-end interacting with customers, and a back end that manages i.e. data or other processes that you might not want users to access.
In AWS, you have virtual private clouds (VPC) that are essentially a private network inside of AWS. Think of it like a fortress inside a bigger territory, with subnets that can be public (i.e. your website) or private (i.e. your database with customers data). Each subnet can contain one or more EC2 instances and can have one (or more) IP address.  
  
You probably want customers to access the website, but i.e. only the website can query the database with data, or, today's standard, protect the EC2 and database, and only have the load balancer in the public subnet.
  
A VPC can also either be open to the internet, with an **Internet Gateway** to interact with the outside world, or it can only approve traffic from a pre-approved network, not the internet; in this case the gateway is called _Virtual Private Gateway_ and it refuses all Internet traffic and only allows connections from an approved network; it is in fact an encrypted VPN connection to your company internal Network or data center.
If you have special regulatory or performance requirements, you can even rent a dedicated fiber line through _AWS Direct Connect_, that connects your data center with the VPC within AWS. 
  
**In terms of security checks, there are 3 security checkpoints related to VPC:**
1. **VPC Internet Gateway (or Virtual Private Gateway)**
2. **Subnet**  --> Network ACLs
    every packet entering or exiting a subnet is checked for its identity in a stateless manner, through a list of admitted sources or a blacklist of prohibited sources (Network access control list or ACL), similar to a simple passport control.
3. **EC2 Instance**  --> Security groups
    within the subnet, there’s another security checkpoint when entering the EC2 instance. Multiple instances might have different access rules or ports. Security groups, a stateful check that recognizes the packets that leave the instance and automatically lets the responses to that packet in. By default, it does not allow any incoming traffic, all ports are closed (exit is always open instead). 
  
![image](https://github.com/user-attachments/assets/5ab6bfd3-8287-4c4d-ae9e-6c0e7ec3210d)  
  

When a user types your URL in the browser, _Route 53_ (AWS DNS) directs the browser to the right IP address, based on different rules, such as customer location, latency, CDN settings from Amazon _CloudFront_, etc.  
Route 53 can also be used to register domain names.  
    
***  
  
### Storage  
  
EC2 instances are virtual machines, they do have a hard disk, but since instances come and go, data gets deleted every time an instance is closed, it is not persistent.  
Storage instead usually wants to persist. Amazon de-couples storage from EC2 instances, so that you can attach a storage volume to an EC2 instance but data does not get lost if you terminate that instance.  
  
**There are 3 main storage services:**   
  
**EBS = Elastic block store**, Fast write. data is treated as blocks, pieces of files. Better for editing files because i.e. only the part of file that is edited gets re-uploaded to EBS. This is the typical hard drive of a laptop.   
Limitations: if you want to attach it to an EC2 instance, EBS must be in the same availability zone.  
Doesn’t scale up when full.  
So while it persists when you close an instance, it is still designed to be the hdd of one instance, one user at a time.  
  
**S3 Simple storage service**  
First AWS service, together with EC2  
Fast read, slow write.  
This is more for websites: web enabled, each file has a URL, serverless (no EC2 needed).  
Data is treated as objects (=files) in buckets (=folders) with versioning and permissions configuration.  
Data is usually stored in 3 facilities to reduce probability of data loss.
You can select hot or cold storage, depending how often you edit and access the data (cold is cheaper):
- S3 Standard: frequently accessed, millisecond resp. i.e. static web sites
- S3 Standard-IA: infrequently accessed but milliseconds resp.
- S3 Intelligent-Tiering: data with unpredictable access frequency.
    - Moves files between S3 Standard (when file is used) and S3 Standard-IA (after file 30 days not used)
- Amazon S3 Glacier (few times a year):
    - Instant retrieval: milliseconds
    - Flexible Retrieval: few minutes to a few hours.
    - Archive: hours  
  
Typical for audit data, where you can also set vaults that do not allow editing or deletion for a certain number of years.  
  
In S3, you can set lifecycle policies i.e. so that i.e. data stays hot for 90 days, then cold for 5 years, then glacier for 10 years.  
  
**EFS elastic file system**  
EFS is a managed file system, typically the shared drives in a company.  
EFS ensures you always have enough space (automatically scales up and down), back-ups are taken, redundancy in case one drive fails, etc.  
Multiple EC2 instances can connect to it simultaneously (unlike EBS).  
It’s a Linux file system.  
Also, unlike EBS, it must not be in the same availability zone as the EC2 instances; however, it must be in the same region as the EC2 instances accessing it.  
  
### Databases  
  
AWS supports Oracle, Microsoft, Postgres and more.
You can migrate one of these from premises to EC2 using **lift-and-shift** migration (= as-is, copy-paste migration).  

The second option is using **Amazon Database Migration Service** (DMS): 
- Source db remains fully operational during migration
- Database can be of the same type or even different types, in which case DMS converts schema and code through the AWS schema conversion tool.
It mirrors your on-premises environment and keeps your control as it is on-premises.

Another alternative is to use a more managed service such as **Amazon Relational Database Service** (RDS), which supports the same databases above and offers:
- Automated patching
- Backup, reduncancy
- Failover, disaster recovery
While still ensuring ownership on:
- Schema
- Data 
- Network 

So i.e. you have RDS for MySQL, which offers the same as MySQL with the features above. This allows to replicate the high level of control of the on-premises experience, and has some automations but still several manual management tasks.  
  
Another product, the next step in automation, is **Amazon Aurora**:
- Compatible with MySQL and PostgreSQL, offers the benefits of RDS + is faster that MySQL and Postgres.
- If supports up to 15 read replicas, or read-only copies so that users can query concurrently and not wait.
- Continuous backup to S3, versioning (point-in-time recovery).
- Has a serverless option, so if you want it’s all automatic.  
  
Another one is Amazon **DynamoDB**:  
No-SQL, serverless. It’s a key-value store, milliseconds response time, highly scalable.  
Sarebbe servito all’INPS  
  
Amazon’s take on SQL vs no-SQL: Relational is for analytics when you need to join tables with some minimum complexity.  
No-SQL is for everything else because it’s cheaper and faster. When you need one table only, no matter how big, you go no-SQL, they say.  
  
**Amazon Redshift**  
This is Amazon’s Data warehousing as a service.  
Their take is that it’s different to look at data now, i.e. real time, than looking about data in the past.  
DWH is for the past, not the present.  
  
Other database types:  
- Amazon DocumentDB (compatible with Mongo)
- Amazon Neptune (Graph, for social networks and recommendation engines, fraud detection, etc.)
- Amazon Quantum Ledger Database (QLDB): immutable records for compliance (supply chain tracking, banking or financial records, )
- Amazon Managed Blockchain (same as above but de-centralized)  
  
Additionally, AWS offers caching services (Elasticache, DynamoDB accelerator) to make databases faster if needed.  
    
***  
  
### Security  
  
AWS has a shared responsibility model, which means that AWS manages security of the cloud, while the customer managed responsibility in the cloud.  
  
![image](https://github.com/user-attachments/assets/894b7f55-d077-4fb1-a2ef-e209d96cd3fe)  
  
![image](https://github.com/user-attachments/assets/70a5cc60-c8a7-45fa-a8e3-1ae05e88249e)  
  
An AWS account has a root user who owns the account and has unlimited access.
The root user can configure access for other users through the AWS IAM (Identity and Access Management).  
By default, a new user has zero permissions.   
You can grant access to what a user needs, using a principle called the principle of least privilege.  
A privilege is also called an IAM policy, which consists of:  
- Effect (allow or deny)
- Action: the API call, or what it does
- Resource: the object of the API call.  
  
For simplicity, you can attach a policy to a group of users (IAM groups).
The last concept is role (IAM role): a bunch of temporary permissions associated with it.  
  
AWS provides SSO, i.e. uses your company login for AWS as well. It calls it identity federation.  
  
When the use of AWS grows in a company, multiple clouds can be generated, it can become chaotic very quickly.  
_AWS organizations_ helps you manage this complexity of multiple AWS accounts.  
One feature is Service Control Policy (SCP), where you can manage each and every single AWS API that a user or an organization unit has access to.  
  
In terms of compliance, AWS offers several pre-built reports and guidelines to help you be compliant with several authorities. _AWF Artifact_ collects knowledge and reports on compliance.   
  
**DDoS – Distributed denial of service**  
These attacks try to overwhelm your system to the point that it cannot provide service to your customers. It’s distributed because only multiple machines working together can cause it. AWS is well protected against those.  
  
AWS encrypts data both at rest and in transit. At rest means on S3, or database, etc.  
In transit means when it leaves the AWS cloud, i.e. when a SQL client on a laptop queries a database on AWS, Amazon uses SSL (secure socket layer) which encrypts data.  
   
_Amazon Inspector_ analyzes your cloud for security issues and proposes solutions.  
_Amazon GuardDuty_ analyzes traffic to monitor for any anomaly.  
  
  
***  
  
### Monitoring  
  
AWS has tools for monitoring operations: **Cloud Watch** monitors in real time things like CPU utilization in the EC2 instances, you can create thresholds for metrics that trigger alarms, it has a dashboard feature that allows to group metrics together.
This can reduce MTTR (mean time to resolution of cloud issues) and TCO (total cost of ownership).  
  
_CloudTrail_ is an auditing tool. Since AWS is all APIs, everything is an API request. Every request made to AWS gets logged into the CloudTrail engine, who, when, ip address, tool used and request result.  
  
_AWS Trusted Advisor_ is an automated advisor that advises on how to be more efficient, more secure, or to save money, based on industry best practices.   
It checks your account based on 5 pillars:  
- Cost optimization
- Performance
- Security
- Fault tolerance (backups, using multiple zones, etc.)
- Service limits (when you go near the limit of space, CPU, etc.)  
  
For example, if your root user is not protected through MFA (multi factor authentication), if you haven’t backed up some data for a long time, or if an EC2 instance is under-utilized, it will let you know.  
  
Trusted advisor is only partially available for Basic and Developer support plans, fully available for Business and Enterprise.  
  
![image](https://github.com/user-attachments/assets/83161f30-cbbd-41b6-bf3c-1ebd154d693b)  
  

  
***  
  
### Other
  
**Pricing**  
Many AWS services offer a free tier, which can be permanent (up to a number of calls), 12 months. An organization can receive a single bill that has detail of each account.  
**AWS Budgets** allows you to set custom budgets and receive a notification when you reach i.e. 80% of limits.  
**AWS Cost Explorer** allows to analyze how you spend money on AWS, with 12 months of history. You can tag your resources and do analysis by tag.  
  
**Support**  
- Every customer gets free _Basic support_. 24/7 CS, documentation, limited Trusted Advisor.
- _Developer support_: basic support + email access to CS with response within 24 hours, 12 if system is impaired.
- _Business support_: Dev support + phone access to CS, 4 hours is system impaired, one hour is system is down + full Trusted Advisor
- _Enterprise support on ramp_: Business support + 30 minutes response time for business critical workloads + pool of Technical Account Managers (TAM)
- _Enterprise support_: Business support + 15 minutes response time for business critical workloads + designated (but not dedicated) Technical Account Managers (TAM).
  
TAMs provide troubleshooting plus i.e. provide well architected review, using the well architected framework, or operations review, etc.  
  
**AWS Marketplace**  
Curated digital catalogue to find, deploy and manage third party software running in your AWS architecture.  
One key feature is one-click deployment, that allows you to use the software without the need to install and manage the environment for the software to run.  
Almost all vendors in the marketplace allow you to use your existing yearly on-premises licenses also in the cloud.  
Some vendors also offer on-demand pay-as-you-go options.  
Apart from the standard prices, you have additional custom features such as the ability to negotiate contract terms with the vendor, or you can create a private marketplace with software pre-approved by your company, integration in your procurement systems, cost management tools.  
  
**Migration to AWS**  
AWS Cloud Adoption Framework (CAF) is a playbook to help you involve the right people and key focus for each. It is organized in 6 areas, 3 business and 3 technical:  
  
Business:  
- Business
- People (i.e. HR)
- Governance
Technical:
- Platform (i.e. software architect)
- Security (i.e. IAM, who gets access to what)
- Operations  
  
These inputs are used to build the _AWS CAF action plan_ which helps you through the process.  
  
When you migrate, for every software that your company runs, you can choose between 6 R’s (6 options):  
1. **Re-hosting** = lift and shift: no changes, just mirror them on AWS. This is the easiest and leaves re-engineering for a later stage of never.
2. **Re-platforming**: a few cloud optimizations but no code changes.
3. **Retire**: retire the applications that are no longer used, usually up to 10-20% of all company apps.
4. **Retain**: some apps could be retired in a few months. In this case you keep them on premises until they are retired.
5. **Repurchasing**: i.e. moving from a legacy software to new one, i.e. from old CRM to Salesforce or from old database vendor to cloud native database.
6. **Refactoring**: you write new code.  
  
**AWS Snow** Family is a family of devices to ease data transfer instead of moving data on the Internet  
- _AWS Snow Cone_, **8TB** of data and edge computing (EC2). You can order from the management console, gets shipped to you, you copy your data, ship back to Amazon, they copy it on an S3 on your account.
- _AWS Snowball Edge_, designed for capturing data streaming and can compress data. Can be storage optimized (**80 TB**) or compute optimized.
- _AWS Snowmobile_ is an escorted truck that is driven to you and can attach to your server like a new network server. Can hold up to 100 PB (**100.000 TB**).
  

**Machine learning**  
**Amazon SageMaker** offers a variety of tools including pre-trained models etc.
_Amazon Augmented AI (A2I), Amazon Lex (Alexa)_ to build chatbots, _Amazon Textracts_ to extract text from documents, _AWS DeepRacer_ to experiment with reinforcement learning, _AWS Ground Station_ lets you rent a satellite.  




**Architecture**    
How do you know if your architecture is good?  
**AWS Well Architected Framework** allows you to evaluate your architecture on a few dimensions:  
- Operational excellence, deliver value and optimize processes.
- Security, data integrity, using encryption.
- Reliability, recovery from failures
- Performance efficiency, right EC2 type based on type of work.
- Cost optimization, check if you have oversized EC2.
- Sustainability, environmental.  
  
It’s a self-service tool that allows you to improve your architecture even without an architect, which is still recommended but not 100% necessary.   
  

***
  
### Conclusion  
  
Key take of this course: **the main benefit of the cloud is that you save human effort**.  
All the rest is the usual dilemma of rent vs buy.   
  
Main benefits of the cloud:  
1. Trade fixed cost with variable cost.
2. Economies of scale (AWS buys a lot of hardware)
3. Constantly and immediately adjust hardware capacity to your needs.
4. **Easy to experiment**: you can try things at very low cost and delete them if they don’t work. Would be much more difficult on prem, i.e. buying hardware and software.
5. Save from Data centers overhead.
6. Go global in minutes (i.e. a US company to open a data center in DE).  
  