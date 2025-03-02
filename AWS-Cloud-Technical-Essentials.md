This course is an [AWS intro for technical people](https://www.coursera.org/learn/aws-cloud-technical-essentials).

You don't need an AWS account, but in case you want one:
- [Getting started with AWS](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html)
- [AWS free tiers explained](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-free-tier.html)
- [Monitoring costs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html)


We will build an employee directory, with the following architecture:

<img width="713" alt="image" src="https://github.com/user-attachments/assets/0e34176d-0737-43b1-8599-991761e06d54" />  


AWS starts from the **Management console**; from there, you can search for the services you need.
When you work with the cloud, **always check which region you are in**, i.e. if you don't find an EC2 or something, you might be in the wrong region.

**IAM**

First things first, as soon as you create a AWS account, enable MFA for the root user and create other users for your daily tasks, including administrative tasks. Do not use the root user on a daily basis, but only when strictly necessary. This mitigates risk for your account.

**IAM users** can be grouped into **IAM groups**; both have **IAM policies** attached, which define what they can do. However, it is best practice to **assign policies to groups and not to single users**.
Applications, such as EC2, can have **IAM roles**, like temporary access to a defined set of set of IAM policies, which will be revoked  after a defined period of time, i.e. when the task or project is complete. These roles allow i.e. an EC2 instance to access S3 or a database, or a user to kind of bypass the login step when logging in from another AWS cloud.


**Compute**

The basic service is **EC2**, a virtual machine, but containers and lambda are both serverless and have been added more recently: lambda for small (i.e. runtime <15 mins) programs written in pyton or other languages, containers for off-the-shelf applications.  

Here's is [EC2 documentation](https://docs.aws.amazon.com/ec2/) to get started.
EC2 instances are located in networks called VPC (Virtual private clouds); containers also need that, while lambda doesn't.  
On EC2, you pretty much use it like a laptop that comes with a selected OS; you can install whatever programe you want taken from the internet. You choose CPU, RAM and network connectivity speed.  
When you have configured your instance the way you want, you can save the image (AMI=AmazonMachine Image) so that next time you need it, it's ready to go, you don't need to re-install things.  
These are the things you do with an instance, similar to what you do with your laptop. stop-hybernate is like sleep on a laptop.  
**Attention!** Terminating an instance is like throwing away your laptop. 
An EC2 instance needs updates and patches, so not fully serverless. However, this is often the easiest first step when migrating from on-premises, because it doesn't require a lot of re-factoring. i.e. if you have a big, monolithic application, the easiest is to migrate it to EC2.

<img width="726" alt="image" src="https://github.com/user-attachments/assets/7310ffa3-c4ff-462e-90cb-d92bede3f0c8" />

A more flexible option is using **containers**; in this case you get the benefit of containers vs. EC2 (virtual machine). Containers are more portable (smaller and load faster) and cloud-agnostic, i.e. you can bring them to another cloud provider or on premise and vice-versa.   One example is if you have a microservices architecture that needs to scale up or down easily. In this case with many apps, containers are usually the best.  
Containers also help with portability between test and production environments, minimizing the inconsistencies between different environments and so the deployment process.
  
**Serverless** abstracts from everything that EC2 still needs, like patching, load balancing, availability zones, etc.  
It also changes the shared responsibility model a bit, as Amazon takes care of security patches, while you are left with access management and data encryption.
So if you want to use containers (Docker or others), you can orchestrate them with Kubernetes (EKS) or Amazon's alternative (ECS), but these run serverless on **AWS Fargate**. Fargate still needs VPC and subnets.
If you want to run small pieces of code, then the service is called **AWS Lambda**:  
It executes i.e. python (Java, JScript, etc.) files in response to a trigger event, such as a GET request, or other AWS events.  
It scales automatically, but has the limitation that **run-time must be below 15 minutes**.
It is preferrable to the EC2 instance especially for **infrequent triggers**, so you don't have to pay for an EC2 instance that stays up all day to process rare events. Lambda charges you per run-time, so a perfect case for a deamon listening essentially for free.

Here's a video of how to create an EC2 instance **ADD VIDEO TO S3**


**Networking**  

While a Lambda function doesn't need a VPC, when you launch an EC2 instance, it comes with a network around it, like walls protecting a computer.  
AWS creates a VPC for you automatically. However, we will now learn how to build a VPC tailored for our needs and with increased security compared to the default VPC.  

Steps to build a VPC:
- Choose your region and AZs (typically 2 for risk mitigation)
- Assign IP addresses using CIDR notation, i.e. 10.0.1.0/24. CIDR defines which portion (in bits) of the IP address is fixed (the rest can be any number between 0 and 255). i.e. 10.0.1.0/24 means that the first 24 bits (the first 3 parts if the address, 10.0.0) are fixed; the last piece can move between 0 and 255, so you have 2555 addresses available, which is of for small networks.
- Create **subnets** (normally one public i.e. for a web server, one private for the database) for each AZ. The difference is defined by a **route table** that lists, within the VPC, the subnets that are accessible; those not in the list, are not accessible = private. ROut table is created automatically but you need to manually add the subnets you want exposed. 
- Create an **Internet Gateway** and attach it to the VPC, to connect the VPC to the Internet; 
- or, a **Virtual Private Gateway** that only connects to your computer or on-premises server 
- Create a custom route table that connects subnets to the gateway, if needed.

<img width="400" src="https://github.com/user-attachments/assets/687ca64c-dd2f-42c7-a1c6-93e2e03b247a"/>


Here's the network we want to build:  
<img width="600" alt="image" src="https://github.com/user-attachments/assets/7580a039-f910-489f-af99-231f2471a32b" />


Here's how to create a VPC:  
<img width="600" src="https://github.com/user-attachments/assets/d5469782-92d0-4ded-9d41-5fb1be1ad5a7" />

A Subnet:  
<img width="600" src="https://github.com/user-attachments/assets/2c64c9c8-9620-4a68-a89d-2a9594f02ee2" />

An Internet Gateway and attach it to the VPC:  
<img width="600" src="https://github.com/user-attachments/assets/6d10ef4c-7bbd-41c1-a331-15af6de3157a" />

A custom route table:
**link to video, as audio is also needed**

**Securing (or opening) the network:**
- Security group: this comes mandatory with every EC2 instance; **inbound closed, outbound open by default**; stateful, so you just configure access once for both in and out.
Optionally:
- ACL = access control lists; a firewall build around each subnet, defining rules both for inbound and outbound; it's all **open by default**; stateless, so remember to set both rules, for the subnet to allow traffic both in and out.

How to set up a security group:  **add video security groups**


How to set up an ACL:  **add video ACLs**


**Storage**

Storage can be of 3 types:

- **File storage:** traditional way, i.e. Windows explorer: folder structure, data of a file are all together, faster write the first time, but slower updates. EFS=elastic file system offers this option, useful for i.e. web sites that have a folder hierarchy.
- **Object storage (S3):**  like File storage, but no folder structure. S3 is detached from EC2, you don't mount it, on the opposite, can be  accessible, if configured, from everywhere in the web. You can group the objects in folders, but there is no real hierarchy, it's only for users to kind of search more easily. You can use IAM policy or S3 bucket policy, which is attached to that particular S3 bucket.
- **Block storage:** partitions data (in blocks), faster data updates, for small data, expensive
  - Needed when you launch an EC2 instance, as boot volume; can be 
    - internal to the EC2 (**Instance store**), meaning you use part of the server's hard disk --> faster, but you lose it when you terminate the instance, so it's not for data, but to host the OS or the applications
    - external (**EBS=elastic block store**), this is for frequently updated data, like databases, survives after the instance is stopped or terminated. can be SSD or normal disc. EBS snapshots backup your EBS data in redundant locations to ensure you don't lose your data. normally can be connected to only one EC2 instance at a time, so it's not for photos or web sites.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/169ebaf3-dabe-4fbb-adcc-c96ae47b3bf4" />

<img width="640" alt="image" src="https://github.com/user-attachments/assets/10e43208-7b76-4c8b-88be-b06bc74cb60a" />


**S3 installation video**


**Databases**

You can install your favorite database on EC2, or use a managed database like RDS, which takes care of everything apart from building and querying data in it. You can create 2 DB instances in different AZs and it will keep the 2 in sync automatically.
RDS is an AWS managed version of SQL server, My Sql, Posgres. It charges per hour, including when idle.
Amazon Aurora is an Amazon product, cloud native, faster than i.e. SQL server or my SQL. 

<img width="600" alt="image" src="https://github.com/user-attachments/assets/27915619-7289-4dbe-bb7a-d9459d1e6889" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/9ae58856-8956-457d-9bed-d9a657589d41" />

**video set up RDS**

A cheaper option when you don't have to join tables, but i.e. only have one table like an employee directory, is DynamoDB, a document database that charges per use and not per time active. 
There are other options, a document db that allows more advanced queries and better ACID, a graph, and a blockchain.

<img width="605" alt="image" src="https://github.com/user-attachments/assets/ef669416-17d2-46e3-a7aa-99a5f1f7e344" />

**video on DynamoDB**


Un breve riassunto di cosa vuol dire ACID, finalmente spiegato bene da chatGPT:  
| **Proprietà** | **Descrizione** | **Esempio** |
|--------------|----------------|-------------|
| **A** → **Atomicità** | La transazione è un blocco indivisibile: **o tutte le operazioni vengono completate, o nessuna viene applicata**. | Se trasferisci 100€ da un conto all'altro, i soldi devono essere **rimossi dal primo conto e aggiunti al secondo**. Se una delle due operazioni fallisce, la transazione viene annullata. |
| **C** → **Consistenza** | I dati devono rispettare **vincoli e regole definite dal database** prima e dopo la transazione. | Se un vincolo dice che il saldo di un conto non può essere negativo, una transazione che porta il saldo sotto zero verrà bloccata. |
| **I** → **Isolamento** | Le transazioni eseguite contemporaneamente **non devono interferire tra loro**. | Se due utenti prenotano l'ultimo biglietto di un concerto allo stesso tempo, solo uno dei due deve riuscire a comprarlo. |
| **D** → **Durabilità** | Una volta completata, una transazione è **permanente** e non può essere persa anche in caso di crash. | Se un pagamento è stato completato e il server si riavvia, l’operazione deve rimanere registrata nel database. |




**Monitoring**

Now that you've built the app, you want to monitor it's adoption and eventually scale up or down.  

**Amazon Cloud Watch** 

It allows you to create dashboards with several pre-built metrics and others that you can create. You can share them with other users.
You can set various alarms when thresholds are met, and you can configure automated actions if needed, i.e. messages to email addresses, but also auto scaling and others.
Auto scaling opens and closes additional EC2 instances based on rules that can be defined by the user.
You define a template for the EC2 instances that will be needed (i.e. the same as the one currently running), and an auto-scaling group (i.e. network, AZ, how many instances, under which conditions, connect to load balancer, etc.)
EC2 auto scaling will take care of the rest.

**ELB=elastic load balancer**

This is a little jewel: designed for high availability and scales automatically with no configuration needed. works at region level, so no need to swt AZs.  
The load balancer listens for and receives i.e. http requests, selects the receiver (EC2 instance, lambda or IP addresses) based on pre-defined rules, checks that the receiver is healthy, forwards the request, receives the response and sends it back to the requestor. so really stays in the middle.

**Video load balancer**


**Serverless**

The same application that we built in this course, can be built more easily using lambda:

<img width="776" alt="image" src="https://github.com/user-attachments/assets/a2885515-c854-4ec9-aff2-9872468e7a50" />

Not how you don't need to create VPC, security groups, load balancers, etc. because the networking part is taken care of.


**Amazon Bedrock and Amazon Q**

Bedrock gives you access to LLMs. ALlows to fine tune a model or add repositories of company data to improve responses throug RAG.  
Q is a chatbot powered by Bedrock, so it's like AWS' chatGPT, specialized in AWS questions.  




