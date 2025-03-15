Not long ago, data engineers used to be software engineers who would build the software applications used by the company for their operations. 
Data and the data warehouse were seen just as either a byproduct or one of the many other software applications.
Over time, as (awareness of) the value of data grew, the role specialized. 
Today, data engineers are the backbone of every business operation that consumes information; however, they don't get the glory they deserve at the moment. 

The specialization will focus on the central block and the undercurrents.
<img width="756" alt="image" src="https://github.com/user-attachments/assets/997c4bb8-e26f-4544-9879-b903a1793976" />


This first course, will introduce you to these topics:  
<img width="778" alt="image" src="https://github.com/user-attachments/assets/051274d5-b7b3-4b32-89ea-eba236501d4b" />


## Week 1: Thinking like a data engineer - Stakeholders and business value

Main stakeholders for a data engineer are those before and after you in the value chain; a good relationship and open communication with both is essential to make a good job:

<img width="767" alt="image" src="https://github.com/user-attachments/assets/eb9d48d0-2b3b-4962-bdab-cedea0aed4dd" />

The ultimate goal of any data job is to create business value, so as Bill Inmon says, use the same logic that a famous bank robber used; when asked "why do you rob banks", he answered "because that's where the money is". Follow the money, and don't get lost in new technical tools or technical details.
If you notice (like I did at Sunrise) that your team is seen as a cost center, it means that you didn't do a good job following the business value. So the first thing when you meet an executive, is to ask what they are trying to achieve, and figure out how data can help with that.
Also, sometimes you can help someone whose job does generate cash for the company; in that case, you don't want to simply respond to their requests, but offer to go one or more steps forward, and really build value-generating solutions that really go to the heart of the organization.

Some elementary forms of value include:
- increase revenue
- reduce costs
- launch a product


*Translate stakeholder needs into requirements, and vice versa*
Part of your job is to translate business and stakeholder requirements into system requirements.
System requirements can be separated into functional and non-functional requirements where functional requirements are kind of user stories and non-functional requirements are about the how you are going to implement these user stories.

<img width="703" alt="image" src="https://github.com/user-attachments/assets/50e89a75-0df1-4c71-a50d-4f7963dd4d92" />

Part of this process is also to evaluate the *data literacy of your stakeholder(s)*: i.e. you cannot serve a dashboard if someone cannot use it, so it is fundamental to assess and accept whaetever level of data literacy the stakeholder might have, and adjust to it or take the necessary measures, i.e. having someone help this person. SO try to understand how the data would ideally be used and how this will translate into business value.

At the same time, as you gather requirements, it is important to *translate what you'll build into business terms*; this is equally important as translating business to system language.
It is fundamental that you *understand the business audience and their technical skills* in order to use the right language.
As a rule of thumb, unless someone's linkedin shows technical roles, or makes technical questions, you want to assume that they don't have a deep technical knowledge, so domn't use technical terminology, or enter into technical details like source system, destination system, languages etc. Make an effort to speak their own language.

More details in this [podcast with data executive Sol Rashidi](https://www.listennotes.com/podcasts/monday-morning/154-sol-rashidi-getting-b2Bjy6Fr-4P/#google_vignette)

Here's a framework you can use to lead requirements gathering conversations:

<img width="762" alt="image" src="https://github.com/user-attachments/assets/3877f13d-d200-461f-a57e-49c47179c54a" />

In particular, asking how the stakeholders are going to use the data, gives you useful insights into what they really need and whatthey might not be telling you; Do they need real time data? 
In the example provided, the request was about real time data, in order to build a dashboard and a recommendation engine; probably the real time data is only needed for the recommendation engine but not for the dashboard; so asking how they are going to use the dashboard might bring you to the conclusion that the part of the data needed for the dashboard is not needed in real time, but maybe daily.

Another important point is the follow-up meeting with the software engineers; for example, What kind of changes or disruptions can I expect in the data? or can I implement an automatic check that makes sure that the schema has not changed or the columns in a view or table have not changed?

Here's a framework that you can use to manage any data engineering project:

<img width="781" alt="image" src="https://github.com/user-attachments/assets/3143cd7f-936d-451a-8c8f-b936cb6f3ecc" />



## Week 2 - Data lifecycle

**Overview**  
The first step is the **Source systems**, on which you normally have little control or visibility.  
It is important to get to know these sources and assess any changes coming, downtime, or other issues that can break your pipeline.  
In a perfect world, they serve data through a reliable API; however this is not the reality for most companies today.  
You will rely on files, databases of various type, IoT steaming, etc.
**The key here is to develop a good working relationship with the source system teams.**  
Key questions:
- how is the data generated?
- How can it change over time?
- how can these changes impact your pipelines?

**Data ingestion** is the second step and often the second bottleneck in the data engineering lifecycle.  
Key questions:
- what's the frequency of ingestion? (batch, streaming and how often)
- what actions can be taken with streaming compared to batch? Streaming is much more complex (time, money, maintenance, downtime), so you want to justify with a solid business case, i.e. fraud detection.
- how do I do CDC, push or pull?

**Storage**
Storage can be split into 3 levels:  

- bottom layer: hardware+processing  
  - SSD is 2-3x more expensive than HDD
  - RAM is 30-50x more expensive than SSD
  - Networking, caching and compression help speed up data movements.

- mid layer: Storage systems
  - Database management system
  - Object storage
  - Apache Iceberg or Delta Lake, which allow querying files efficiently
  - Cache and memory-based storage systems (i.e. REDIS)
  - Streaming storage (Kafka, AWS Kinesis)

- top layer: Storage abstractions
  - Data warehouse
  - Data lake
  - Data lakehouse

As a data engineer, you will spend the majority of your time on the top layer, based on requirements of:
- latency
- scalability
- cost  
However, you will be more effective if you have knowledge of the middle and the bottom layer as well.
Not knowing the different options can lead to significant costs, slow pipelines, or other issues.

**Queries, modeling, transformation**
This is where you start adding value. 
You normally query structured and semi-structured data in SQL, cleaning, aggregating, filtering to make data as simple to use as possible for analysts and data scientists.
Modeling includes de-normalization of the data, to make it simpler to analyze with fewer joins.
Transformation includes adding a timestamp, map data to correct types (string, integer, etc.) or put records in standard format, enrich a table (adding columns), or featurize data for ML (one hot, etc.).


**Serving data**
The spirit here is not only to make data available, but allowing different clients extract business value from data.
- BI teams, through reports and dashboards
- Operational analytics, or monitoring real time data and take action
- Embedded analytics, or consumer facing analytics products, a dashboard in my eBay for example
- Reverse ETL, i.e. analyze and clean data hand-written by sales people during meetings with prospects, and then feed them back to the CRM system.


- Machine learning is usually more complex and can involve feature creation plus real time data, or lineage, etc.


**Undercurrrents**

Data engineering used to be, until 10 years ago, mainly a software engineer job, focused on tools and technology.  
Today, the role has abstracted from these, but the scope has expanded.  
Undercurrents are part of this scope expansion and spread across the whole end-to-end lifecycle.

Security:
- always apply the principle of least priviledge
- don't ingest sensitive data whenever possible, or at least mask the sensitive data
- take a security mindset, be defensive

Data management:
- mainly data governance, rules and processes to ensure quality, security, privacy, and availability.
- at the core, data quality is data that helps stakeholders solve their problems, adds value to the organization.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/a05c7d1f-7789-4beb-9b81-3cc3b0f9e4d1" />


Data architecture:
A data engineer in a large company is usually not involved with design choices. However, in smaller companies, he is, and in general, it helps to understand what the architecture is about, in order to take good small design decisions when needed.
Key principles:
- Good architecture supports the data needs of today, but also of tomorrow; **it takes evolving needs as a constant.** it's not a one time job, but an ongoing effort
- It makes flexible and reversible decisions (easier with the cloud)
- Carefully evaluates trade-offs 

<img width="494" alt="image" src="https://github.com/user-attachments/assets/7bde8bb2-45a7-481a-9c40-736ff8984e08" />


Data Ops:  
DevOps applied to data products.

Philosophy:  
<img width="600" alt="image" src="https://github.com/user-attachments/assets/ddda9ea4-8b5c-4a53-bcfe-30538683b7d8" />

Pillars:  
<img width="600" alt="image" src="https://github.com/user-attachments/assets/72e929be-7701-4579-8e62-40180615928a" />

Automation:  
<img width="600" alt="image" src="https://github.com/user-attachments/assets/6f9b95d1-6086-478a-a146-3129bc7f5ed6" />


Monitoring:  
<img width="600" alt="image" src="https://github.com/user-attachments/assets/9ee4df71-1bf9-4453-9b47-d86dda2949ff" />



**Orchestration**  
Automation can have multiple levels, like in her own lifecycle:
1. there is a pipeline, but every step is executed manually
2. some steps get automated, some remain manual (**semi-automatic**) 
3. every task is scheduled to run at a certain time of the day, leaving some space between tasks; this is already automation, and has been widely adopted in the past, i.e. with **cron jobs**.
4. the automatiom process includes dependencies, where one tasks starts when the dependencies have finished. this is the **orchestration**

Popular orchestration tools are:
- Apache Airflow (leading tool)
Newer:
- Dagster
- Prefect
- Mage 

These tools allow you not only to schedule and plan for dependencies, but also define triggers and decision points:  
<img width="780" alt="image" src="https://github.com/user-attachments/assets/1c4e0cc2-42b7-4d6c-a5de-1188236cbf7b" />


**Software engineering**
You need to read and understand code, and write production code that is readable, testable and deployable.
Today's code is 90% less than 10-20 years ago, but still important to be proficient.


<img width="1000" alt="image" src="https://github.com/user-attachments/assets/7d6f672c-962e-4cc7-a88c-f23fb9d6612a" />

**Lab exercise**
You are a data engineer helping a data analyst extract insights from a source system.  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/9ff66bac-58ef-410a-9d08-a12716b99af3" />

You apply ETL and data modeling to serve the data in a star schema.  
<img width="500" alt="image" src="https://github.com/user-attachments/assets/df3b25d8-4f11-474d-b859-1440ad0a6115" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/d19760cb-ab42-4e45-a1be-31e9fb8aa0ff" />

2 important things to notice:
1. Apache Spark is used inside **AWS Glue** (which is an ETL tool) to do the data modeling. Spark creates 3 tables and saves them in csv, parquet or other file format into S3.
2. **Glue crawler** uses Hadoop Hive to automatically allow the data in the files to be queried in SQL from Athena or Redshift. In this case, we use Athena because it's simpler to set up, especially given the one-off nature of the request and the simplicity of the query.
3. **Terraform** essentially is code that replaces going through the management console and set up the network and instantiating the resources needed.


## Week 3: Data architecture

**Good data architecture can only happen when it serves the enterprise architecture, which is a broad concept including both business strategy and business processes of a company.**
Not only that, it should not only react to present changes, but be ready for future business changes that **might** be coming.  
In terms of process steps, it follows most other business and IT steps and architectures, so it is often considered the last piece.  
However, not always data can be extracted if the upstream processes do not allow to collect the right data. So often, the data person must request changes to the upstream systems in order to have the right data that can help create business value.  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/2c15e331-2ff0-4876-8d70-1478b54bc8ef" />

You have the architecture of:
- business processes
- applications 
- IT hardware and software (probably the "systems")
- Data architecture

<img width="500" alt="image" src="https://github.com/user-attachments/assets/7c2fb49a-7c3a-49bc-964b-93fdb7e97c49" />

Another key aspect of data architecture, is that it must always be changing and be ready for the next change. It is not a set up and forget job, or a perfect product that should be admired for its beauty. So the principle of Kent Beck is more than ever important: build (code/architecture) so that it's easy to change. If making a change is difficult, then re-design it so that it becomes simple. In data architecture, 2 elements that allows that are:
- reversible decisions
- loosely coupled components


**Reversible decisions:**
Jeff Bezos is credited for creating the distinction between one-way and two-way doors: is the decision reversible? if yes, a company can take much more risks.
The principle here is to build an architecture made of reversible decisions, or split an irreversible decision into multiple, simpler reversible decisions, so that the company can be more flexible.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/09e54a67-e18c-4b3b-988c-1b06967a4281" />


**Conway's law**  
When you design a system in a company, the first and most important question is "how does the company communicate"?
The data architecture will follow; i.e. if communication across departments is intense, a centralized data system will do well (i.e. Inmon); if the opposite is true, a decentralized structure (i.e. Kimball's data marts) might work better.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/826dc1ca-f021-4c84-b3df-7867763cdcab" />
<img width="450" alt="image" src="https://github.com/user-attachments/assets/b2b0d49e-9d3e-4451-8c68-3c5fe16b439a" />


**9 principles of good architecture**  
<img width="700" alt="image" src="https://github.com/user-attachments/assets/9d255ff9-89bc-4c44-9178-e8d5ec598524" />
<img width="700" alt="image" src="https://github.com/user-attachments/assets/4cd27d13-fc6f-4126-96bd-e78a62469be7" />

The Bezos mandate, that systems would communicate only through APIs, and that these APIs should be open to the outside world, made systems data more stable and predictable, i.e. many changes to the source systems would not affect the downstream teams.
This allowed the birth of **loosely coupled systems**, which means that components can be replaced easily without having to rethink the entire system. This helps reversible decisions.

Other emerging standards:
- in batch processing, moder DHWs are making it easier and easier to do ELT, which is becoming the norm, i.e. all data from the source system is copied to the data warehouse, and then transformed, including delegating some of the custom transformations to downstream teams, i.e. with DBT or SSIS jobs.
- **batch is becoming just a special case of streaming**:  the creator of kafka proposed that all data is treated as events, and handled through messages. a batch remains possible by adding, after the message broker (i.e. Kafka) a data processor that can collect several messages together and serve them as batch to any downstream that migght not accept streaming. This step can be performmed using Apache Beam, which is like a scheduler for Flink or Spark to perform such tasks. Kafka can be the central system of the whole company, as you envisioned in the data engineering course. [Here](https://www.oreilly.com/radar/questioning-the-lambda-architecture/) is an article by Jay Krebs, co-creator of Kafka, about a possible architecture. I think the downside is that you need to understand the lower level manufacturing process of data, the errors in writing new data, and how to correct them efficiently. 


**Choosing the tools:**  

We'll consider a few dimensions:
- On-premise, cloud, hybrid --> go cloud
- Monolith vs modular --> go modular
- Total cost of ownership
    direct + indirect costs
    development + operations for year 1, year 2
    capex vs opex --> the cloud is only opex
    some risk monetization, i.e. the cost of changing your mind, i.e. barriers to exit, how much does it cost to abandon SAP, or Epic systems?
    modular reduces such risk, because you can swap just one component that becomes obsolete, think of a LLM today (2025): you know that tomorrow you'll need something different, more specialized, cheaper, etc.
- Build vs Buy
  - always choose existing solutions unless the solution doesn't exist. 
  - **does your team have the bandwidth and capabilities to implement an open source solution?**
    - yes --> open source
    - no --> managed open source, or commercial
  - do you get any advantage by building open source vs managed? saving the licence cost is usually a small fraction of the total cost of ownership
  - overall, prefer open source or managed open source whenever possible, (why? my interpretation: as it gives you more transparency on the product)
- Server (i.e. EC2), container or serverless?
  - Server requires you to manage the Application, Dependencies and OS
  - Containers, you manage Application and Dependencies --> for heavy workload
  - Serverless, you manage the Aplication --> good for simple, infrequent events
  - Recommendation: **Nobody uses EC2 anymore; use serverless and move to containers and Kubernetes when you outgrow serverless**

**Undercurrents to consider when choosing tools**

**Security**
- Different tools offer different security features; choose tools with strong authentication and best practices.  
- Only use software from reputable organizations and trusted open-source communities.  

**Data Management**
- Understand how a tool implements data governance and security against breaches.  
- Ensure compliance with GDPR and other data privacy regulations.  

**Data Ops**
- Look for tools with strong automation and monitoring capabilities.  
- If using a managed service, review the Service Level Agreement (SLA) for reliability and availability guarantees.  

**Data Architecture**
- Prioritize tools that offer modularity and interoperability with other components.  

**Orchestration**
- Apache Airflow dominates the field, but the landscape is rapidly evolving—choose based on your specific data architecture needs.  

**Software Engineering**
- Consider your team’s expertise and bandwidth


**AWS well architected** framework

it's a sort of checklist and questions to help you find the best architecture:  
<img width="1031" alt="image" src="https://github.com/user-attachments/assets/d3c26032-9793-4b69-ba43-ff460b940bea" />

It also includes a **Lens** that focus on a particulal industry or technology; for data engineering, the lens to watch is **data analytics lens.**  



**AWS Lab**  
Expand the system built in the previous lab, by making the dashboard available to external clients.
An EC2 instance has been added already, so that it can serve the dashboard through a web site:  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/aa731433-4232-4234-942b-045f9d202ecf" />

This follows the principle of the 3-tier architecture, which separates the app in 3 categories:
- Presentation tier; in this case, whe web page
- Data tier; in this case, the S3 + database (Athena)
- Logic tier; in this case, the EC2 instance, where the backend runs and contains the logic, including the code. A broader definition would be the auto-scaling group (which is a group of one or more EC2 instances, depending on the demand) and the load balancer, which routes the request to the right EC2 instance based on workload and availability. 

<img width="500" alt="image" src="https://github.com/user-attachments/assets/980249d0-f469-46e2-b4d0-2d0ab10aba9a" />

The lab is about making sure that the EC2 instance scales up, is secure, and is efficient.  
- Cloudshell (i.e. from the console, search for Cloudshell)
- Install Apache Benchmark --> sudo yum install httpd-tools -y
- Call the site 7000 times with batches of 50 --> ab -n 7000 -c 50 <URL of the site or load balancer>
- Auto scaling groups --> Monitoring --> EC2, to check the system performance (AWS CloudWatch, similar to windows task manager)
- Security: the site is http, so should only be accessible from port 80. Check if calling another port denies access: <URL of the site or load balancer>:90; you see it's open.
- EC2 --> Security groups --> select the EC2 one and make sure it only accepts traffic from the load balancer; then, open the Load Balancer security group and change the inbound traffic rule to only accept port 80
- EC2 --> Auto scaling groups --> click the only one --> Edit --> create a launch template version; this will create a new version of the current scaling template
- select the t3 nano instead of the t3micro, and save
- auto scaling group --> select the only one --> edit --> change the template version from "1" to "latest (2)", so that it uses the template version you just created
- EC2 --> terminate the 2 micro instances; this will trigger the generation of the 2 new nano instances (takes 10 minutes)
- Cloudshell --> repeat the exercise, but now with 1 million calls: ab -n 1000000 -c 200 <URL of the site or load balancer> (takes 5 minutes)



## Week 4: Practical exercise

Requirements can be seen as a pyramid of needs:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/e54e2331-d68b-4d1e-9186-0c0e92e14413" />

- Ideally, you want to start from the top, **understand the business goals**, the strategy; talk with the CEO, or the CTO of the company to get a high level understanding of the direction the company is following.
- then, when you talk with each stakeholders, learn about:

  - the existing solution, the value it delivers, and the limitations and pain points
  - their goals, i.e. their targets, their challenges
  - how they would use the new data to reach their goals 
  - sometimes, evaluation of trade offs is necessary: timeline, budget, scope

- next, translate the business goals into technical requirements. here is an example:  
<img width="500" alt="image" src="https://github.com/user-attachments/assets/e2dcde6b-100f-429d-b7fe-e557e2297760" />


***

**Exercise: translate conversation into requirements and solution for a recommender system**

Can you tell me more about your work so far on this project?  
- input: table with product purchases with product and customer features
- vector embedding of each product-customer combination to find similarities
- output is a list of product ids


So, you’ve already got something up and running? --> prototype  
- yes with partial data
- needs more work to finalize it
- needs to tell how often re-training is needed


format and structure you need for the training data?
- one table
- “customer number”, “credit limit", "city", “postal code”, and "country". And then there’s also a set of product features, including “product code”, "quantity in stock", "buy price”, "msrp", "product line", and "product scale".
- output: rating 1-5 for the product

re-training how often?	
- once a week maybe less frequent
- needs monitoring model output
- would be great if, in addition to serving recommendations on the platform, all the model output could be automatically saved for later analysis.
- for each re-training, will need new batch of training data and possibly in a modified format if we have new product or user features we want to incorporate. 


how you’re expecting the recommender model will be used in production?
- input: user info + browsed product + shopping cart


How fast will the system need to generate recommendations?
- 1-2 seconds

how long does it take to actually run the model and generate recommendations?
- a few milliseconds
- the platform records data of online users in an event log
- assuming the sales platform delivers data in less than a second, another second is left for the roundtrip: ingest transform serve data to the model, return the recommended list to the platform

of how many concurrent users you would expect to be serving product recommendations to?
- now spikes of 10k concurrent, will scale as the company grows

Draft pipeline:  
<img width="700" alt="image" src="https://github.com/user-attachments/assets/c58384cc-7f64-4935-abb6-6bbf2c7b594f" />

**Batch:**
AWS suggests **AWS Glue ETL** for the ETL and S3. S3 is cheaper than RDS or Redshift.

**Stream:**
**Kinesis** is Amazon's alternative to Kafka; **Firehose** saves the effort to write code to store the data received by the data comsumer.
The 2 together provide an end-to-end solution from ingestion to storage in a database or S3.
<img width="500" alt="image" src="https://github.com/user-attachments/assets/27c37525-bd0f-4dca-8953-77497c1de24a" />

AWS also offers to use a managed version of Kafka though **AWS MSK** (Managed Streaming for Apache Kafka), if you are familiar with kafka already.









 














   













