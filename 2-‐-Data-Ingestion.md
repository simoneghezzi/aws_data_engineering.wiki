## Week 1: connecting to source systems

Data sources can be of 3 types:
  
<img width="500" alt="image" src="https://github.com/user-attachments/assets/6e9a3ced-9d58-484f-b6ad-909004e82f62" />
  

### Main source systems:
  
**Databases**
  
- **Relational databases** are the most common source system; the key concept here is that, while normalized databases are still the best way to provide data integrity at the level of the data source, as a data engineer receiving these data, **you can de-normalize as much as you want, to optimize for speed**.

- **NO SQL databases**: created by google and amazon to handle the huge volumns of the internet, addressing the limitations of relational databases. They trade strong consistency, ACID compliance and analysis, with speed. They are perfect for caching data during a site visit, for logging, or to serve updates in social media platforms, where having a little inprecision (= eventual consistency) is fine. However, these would not work in a bank or ecommerce payment systems, where you need to be very precise.

  
  > **ACID:**  
  > Although no sql databases don't come ACID compliant out of the box, you can still obtain full or partial ACID compliance, with additional work and configuration. Besides that, relaxing some of these can give you more speed, but with risks that need to be evaluated:
**In general, there is a trade-off between the risk of losing some data and the speed you can ingest data.**
So keep in mind ACID vs. speed:  
  > - Atomicity: defined sets of transactions are treated as one: either all complete or none of them. Writing to different tables takes time.
  > - Consistency: this is **not** the strong vs. eventual consistency. This is about respecting the database constraints, i.e. stock level for an item cannot go below zero. Testing consistency takes time.
  > - Isolation: concurrent transactions, happening at the same time, are still processed in sequence and separately, meaning that they respect a queue. i.e. if you have 10 items for some product, and you receive 2 orders for 7 each at the same time, the second order will fail because the remaining quantity is 3 and the order violates the consistency rule, that stock cannot go below zero. Isolation takes time.  
  > - Durability: once the transaction is complete, it will stay, even if the database crashes or loses power. this means that the transaction is written to disk and then you receive the message that it is "done". Saving takes time.  
    
  
**Files: Object storage**

S3 is the most typical, it is very flexible and receives all kind of files, csv, json, text, audio, video, binary.
Each object has a unique identifier (UUID); objects are immutable, but can be versioned, so that the same UUID can point to a newer version.
It is a cheap storage, scales infinitely, is redundant, and is typically used in data lakes and lakehouses. 
  
  
**Streaming**

The easiest form of streaming is a log, initially a byproduct of systems and application functioning, used for debugging, today a source of insights about health of a system, cybersecurity, user behavior patterns, or other insights.
  
More in general, 3 concepts for streaming:
- Event
- Message: a record of information about an event, with a timestamp and some information on that event. it's **1 row of a table**.
- Stream: a sequence of messages  
  
Messages and events are often used interchangeably.
  
Given this input, you can process such streams in 2 ways:  
- collect them and process them in groups (**batch processing**)  
- process them as they come (**event router / streaming broker**)  

A streaming broker sits between an event producer and an event consumer and the 3 form a so-called **streaming system**.  
It de-couples communication between consumers and producers.  
Note that you can have one or more event produces and consumers.  
There are 2 types of streaming systems:
- message queue (AWS SQS): simpler, delivers messages FIFO and then deletes them.
- Streaming platform (Kafka, Kinesis): more advanced, delivers messages to the right consumer and keeps track in case re-run is needed. it In other words, it's an append-only log with persistent data.  
  
### Connecting to source systems
  
One of the main issues here is establishing the connection itself.  
Before starting, small recommendation: **connection to systems is usually done not via the Console (repetitive and error prone), but with CLI, SDK (i.e. boto3 for Python), or Terraform.** --> ([refresh provisioning](https://github.com/simoneghezzi/aws_data_engineering/wiki/01-%E2%80%90-AWS-Cloud-Practitioner-Essentials#provisioning-aws-services))  
  
Here we go through the main reasons why there might be connection issues: IAM and network.  
  
**IAM**  
**IAM can be seen as **policies giving identities access to resources**.  
- Identities (the subject): can be IAM user, IAM Group, IAM Role 
- Access (the verb) 
- Resources (the object): S3, EC2, etc.  
  
Note how **IAM roles are temporary, so remember to check that permission has not expired**.  
Also, make sure that, for each step of the process, the resource has access to the other resource it might need to interact with.  
  
**Networking**  
There are multiple network layers: VPC, subnet, EC2 --> ([refresh networking](https://github.com/simoneghezzi/aws_data_engineering/wiki/01-%E2%80%90-AWS-Cloud-Practitioner-Essentials#networking))    
EC2 and most databases need to be inside a VPC and a private subnet. A private subnet is a subnet with no internet gateway attached.  
To connect them to the outside world, you typically use:
- An _Internet Gateway_ to connect the VPC to the Internet (1:1 relationship)
- A **load balancer** in a public subnet to manage requests from the outside world + deliver responses. The load balancer onmly routes request outside-->in and delivers the response
- A **NAT gateway**, also in a public subnet, that processes requests initiated by the EC2 (i.e. to update the OS or similar), but not from outside.  
- Route Tables for each Subnet, that explain where messages should go:
    - i.e. from the private subnet, all outbound traffic must go to the NAT Gateway in the public subnet
    - from the public subnet, all outbound traffic should go to the Internet Gateway  
  
![image](https://github.com/user-attachments/assets/0b30d2d9-2309-499c-a6ad-d51056951e52)  
Note: the load balancer in the picture is outside of subnets, but according to chatgpt it should ne in a public net
  
The load balancer only talks to the EC2, not to the database; the EC2 is the only one that can make seruests to the database.  
To create this, we need to configure security groups and network ACLs:
- Security groups 
    - work at component level (i.e. EC2, database, load balancer); by default, they deny all inbound traffic and allow all outbound traffic
    - they are stateful so if you allow i.e. inbound on port 80, they will also allow outbound on port 80
For the exercise above, the chaining will look like this:  
  
![image](https://github.com/user-attachments/assets/089d59f4-6739-4879-b346-37cbfb5198cf)  
  
- Network ACLs:
    - work at subnet level
    - they are stateless: you need to explicitly define inbound and outbound rules
    - by default, allow all in- and outbound traffic

**If you encounter connectivity issues:**
1. Verify that your VPC has an internet gateway properly attached.
2. Verify that the route tables have appropriate rules to direct traffic correctly.
3. Verify that the route table associations with the subnets are configured correctly.
4. Check security groups to make sure they have the needed rules in place.
5. Review network ACLs to confirm they allow the necessary traffic.
6. Double-check instance configurations to ensure they are associated with the correct security groups and subnets.  
   

***
  
## Week 2: data ingestion  
  
If the data engineering work is composed of 3 high-level stages:
- get raw data
- turn it into something useful
- make it available to end users  
  
then this week is about the first of these steps: data ingestion.  
The world you observe is composed by events that happen continuously; you can capture them as they come, or in batches defined by time, size or number of records. The more granular you go, the closer to streaming you get, until eventually you do streaming, i.e. every one record, every one second, every 10KB. There is no standard defining the boundaries between batch and streaming, and technology has made it possible to process smaller and smaller batches, until the line with streaming is blurring.  
  
![image](https://github.com/user-attachments/assets/912247d9-0ac7-4079-9632-146320c87fbd) 
  

### Characteristics of different source systems

Databases:
- JDBC/ODBC API connectors can be configured to ingest at time intervals, or when the batch reaches a certain size
or you can use:
- ingestion tools (AWS Glue ETL, Informatica)

APIs:

APIs allow to exchange data programmatically (=through code) over HTTP requests and responses.

- they have several limitations, i.e. how much data per batch or how frequently --> **no streaming**
- documentation is not always straightforward
- more modern tools offer better API experience, providing user libraries that simplify the connection.
- there are tools that can help, too.
- recommendation is to **use the standard way** and not invest time to dive into a custom solution unless there's no other option; i.e. respect the limit of how many individual items you can visualize per call, and use **pagination** instead.

Files:
- sometimes ingestion cannot be totally automated, i.e. when you receive it via email or similar
- use SFTP or SCP to ingest files

IoT:
- Sometimes you need to set up a streaming platform to ingest such data, regardless if you do stream or batch

Popular ingestion tools:
- AWS Glue ETL: serverless batch ETL, ingests from most AWS databases, transforms, uses Spark to parallelize ETL.
    - EMR (the old version, offers more control, requires more configuration)
- AWS DMS (Data Migration Service): if you don't need transformation, DMS offers low latency, i.e. for CDC.
- Multi-cloud connectors: Airbyte, Matillion, Fivetran
- For streaming, Amazon Kinesis Data Streams and Amazon Managed Streaming for Apache Kafka (MSK)

**Recommendation:**
**Go batch first**, unless there is a clear benefit for streaming.
Streaming is more costly in terms of time and system availability than batch. Most cases can be covered by batch or micro batch, i.e. every minute.  
  

### ETL vs ELT
  
Traditionally, data would be extracted from the source system, written and transformed into a temporary staging area, loaded into the DWH, and finally the data would be deleted from the staging area. This was due to the high cost of storing and processing data into the DWH.  
More recently, the cloud and new database technologies, such as parallel processing and data lake, **removed this constraint**.  
With ELT, you load data directly, either in the DWH directly, or in a data lake.

**ELT advantages:**
1. Faster: you don't need to plan how you are going to use your data
2. Data faster to end users: you give them the file, they decide what to do
3. Agile: you can iterate with the end users and define the transformation step-by-step

**ELT disadvantages:**
The previous constraint had some benefits, as it forced some data discipline, without which, ELT can easily become EL.  
The T step can be posponed or not done at all, and this can lead to **data swamp**, where you cannot find your way among excessive data that was kept "just in case".  


This just in case is also against the principles of all modern production systems, to keep things as light as possible. So the key is that you must be **very disciplined with transformation**, or at least with **cataloguing** all the data that comes in, before risking to be overwhelmed.


### Streaming  
  
Kafka is a way to make data transfer through a network easier and faster: you move json files as they arrive, and only apply some filtering logic that delivers different data to different destinations. You can replay (re-transfer) these data in case some messages are lost or the consumer has crashed, which is the D in ACID.  
  
AWS Kinesis and Kafka are essentially the same, a Kafka topic is called a stream in Kinesis, and a topic partition is called a **shard** in Kinesis. **Kinesis offers automatic scaling**, i.e, it can add more shards automatically so you don't have to calculate traffic and re-size your kafka as the traffic peaks. Kafka can handle bigger messages (20 MB vs 1MB for Kinesis); most messages are 1KB or less, but video requires Kafka.  
  
The data consumer can be Apache Flink (faster, if speed is everything), Apache Spark (micro batches, can do more advanced analysis), or their AWS managed version, or you can also use AWS Firehose or AWS Glue, or build your own consumer; these tools allow you to process data further, save to S3, database, dashboard, etc.  
  
**Streaming and CDC**  
  
Typically the best practice for CDC today, is to set up kafka to stream the source database log + some sort of tracking of schema evolution, (i..e adding, renamin, deleting tables, columns, views. etc) in case the log does not track it completely or not at all. 
  
***
  
## Week 3: Data Ops    
 
Focus now will be on the first 2 pillars od DataOps:  
<img width="656" alt="image" src="https://github.com/user-attachments/assets/bdfa677e-65c9-4179-9e82-bba18f5a4327" />  
  
Regarding **automation**, we'll build our own Terraform file:    
  
<img width="861" alt="image" src="https://github.com/user-attachments/assets/1f52ffc2-f083-404b-8130-c38b6413d9ce" />  
  
Regarding observability and monitoring, we'll talk to the people that build monitoring products, such as datakitchen, montecarlo, great expectations and gable.  
  
Advice from Chris Bergh, founder of DataOps: **build tests for your code**, don't be a hero that is available to fix his own code when it breaks. Heroes eventually burn out
Don't trust your code, your service, don't hope for the best, prove with testing that your code works. 

**Automation**  
One key concept of DataOps is **CICD**: essentially it means **having tests that validate your code before you integrate and deploy it. This is the essential shift in mentality from the past. It's essentially test-driven-developement.**  
The problem to me is that SQL is more difficult to test than i.e. Python. So the question is if I should just use TRY...CATCH, or some more advanced tool for testing?  
Apparently T-SQL is not enough for automated testing: it can do TRY...CATCH to handle errors, but essentially you cannot do much more.
The way to go about SQL testing is:  
  - Connect to the DWH with Python and run tests in Python  
  - Use dbt  
  - Use more sophisticated tools like Great Expectations  
  
These tools allow CICD-friendly testing, i.e. github actions, integration with Airflow, etc..  
But in essence, **testing data pipelines follows the same rules as testing any other software product**; only you need the right tools that compensate the limitations of SQL when it comes to testing.  
Testing typically happens at every step of the process, when ingesting, when transforming, when serving, etc.  
  
Another important concept in DataOps automation is **version control not only for code, but also for data and for infrastructure (as a code)**, that allows you to roll back to previous versions od your code and/or data and/or your infrastructure.  
  
The third pillar of DataOps is **infrastructure as code**:
It allows you to **version control your infrastructure** in the same way that you do with your code and data.  
  
<img width="792" alt="image" src="https://github.com/user-attachments/assets/811ddf43-1c3c-47db-9ca2-35e6ff944b64" />

Originally this was done using the linux shell (BASH = bourne again shell), tedious to write and imperative; with the cloud came **Terraform**, Ansible and the cloud providers equivalents. All have **declarative language** which looks like a JSON file: i.e.  
  
```
resource <which resource> <give it a name> {options}  
```
    
As you can see, it gives you the desired end state. They are **idempotent**: you can run the same operation multiple times, and the result will always be the same.
i.e. if your command says it wants 5 EC2 instances as end state, Terraform will check how many are running and launch only those missing.  
```
resource "aws_instance" "web" {
  count = 5
  ...
}
```
  
On the other hand, BASH will create 5 new instances every time unless you tell it to first delete all EC2 instances before creating new ones.  
```
aws ec2 run-instances --image-id ami-123 --count 5 ...
```
If you’re managing cloud infrastructure and want safety and predictability, idempotence is a big deal — it reduces risk, errors, and manual cleanup.  


<img width="861" alt="image" src="https://github.com/user-attachments/assets/68979856-0703-4fc7-8844-28907c81f54b" />  
  
<img width="412" alt="image" src="https://github.com/user-attachments/assets/4a5f2468-d0d6-4814-929f-36cf30fd71fd" />
<img width="398" alt="image" src="https://github.com/user-attachments/assets/e654ea78-6921-486e-b701-fe5472f91532" />




  

