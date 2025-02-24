This course is an AWS intro for technical people.
We will build an employee directory, with the following architecture:

<img width="713" alt="image" src="https://github.com/user-attachments/assets/0e34176d-0737-43b1-8599-991761e06d54" />  

**IAM**

First things first, as soon as you create a AWS account, enable MFA for the root user and create other users for your daily tasks, including administrative tasks. Do not use the root user on a daily basis, but only when strictly necessary. This mitigates risk for your account.

**IAM users** can be grouped into **IAM groups**; both have **IAM policies** attached, which define what they can do. However, it is best practice to **assign policies to groups and not to single users**.
Applications, such as EC2, can have **IAM roles**, like temporary access to a defined set of set of IAM policies, which will be revoked  after a defined period of time, i.e. when the task or project is complete. These roles allow i.e. an EC2 instance to access S3 or a database, or a user to kind of bypass the login step when logging in from another AWS cloud.


**Compute**

AWS compute is located in networks called VPC (Virtual private clouds).  
The basic service is **EC2**, a virtual machine, but containers and serverless have been added more recently.  
On EC2, you pretty much use it like a laptop that comes with a selected OS; you can install whatever programe you want taken from the internet. You choose CPU, RAM and network connectivity speed.  
When you have configured your instance the way you want, you can save the image (AMI=AmazonMachine Image) so that next time you need it, it's ready to go, you don't need to re-install things.  
These are the things you do with an instance, similar to what you do with your laptop. stop-hybernate is like sleep on a laptop.  
**Attention!** Terminating an instance is like throwing away your laptop. 
An EC2 instance needs updates and patches, so not fully serverless. However, this is often the easiest first step when migrating from on-premises, because it doesn't require a lot of re-factoring. i.e. if you have a big, monolithic application, the easiest is to migrate it to EC2.

<img width="726" alt="image" src="https://github.com/user-attachments/assets/7310ffa3-c4ff-462e-90cb-d92bede3f0c8" />

A more flexible option is using **containers**; in this case you get the benefit of containers vs. EC2 (virtual machine). Containers are more portable (smaller and load faster) and cloud-agnostic, i.e. you can bring them to another cloud provider or on premise and vice-versa.   One example is if you have a microservices architecture that needs to scale up or down easily. In this case with many apps, containers are usually the best.  
Containers also help with portability between test and production environments, minimizing the inconsistencies between different environments and so the deployment process.
  
**Serverless** abstracts from everything that EC2 still needs, like patching, load balancing, availability zones, etc. It also changes the shared responsibility model a bit, as Amazon takes care of security patches, while you are left with access management and data encryption.
So if you want to use containers (Docker or others), you can orchestrate them with Kubernetes (EKS) or Amazon's alternative (ECS), but these run serverless on **AWS Fargate**.
If you want simply serverless, then the service is called **AWS Lambda**:  
It executes i.e. python (Java, JScript, etc.) files in response to a trigger event, such as a GET request, or other AWS events.  
It scales automatically, but has the limitation that **run-time must be below 15 minutes**.
It is preferrable especially for infrequent triggers, so you don't have to pay for an EC2 instance that stays up all day to process rare events. Lambda charges you per run-time, so a perfect case for a deamon listening essentially for free.

**Networking**  







