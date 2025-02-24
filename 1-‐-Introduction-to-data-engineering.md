Not long ago, data engineers used to be software engineers who would build the software applications used by the company for their operations. 
Data and the data warehouse were seen just as either a byproduct or one of the many other software applications.
Over time, as (awareness of) the value of data grew, the role specialized. 
Today, data engineers are the backbone of every business operation that consumes information; however, they don't get the glory they deserve at the moment. 

The course will focus on the central block and the undercurrents.
<img width="756" alt="image" src="https://github.com/user-attachments/assets/997c4bb8-e26f-4544-9879-b903a1793976" />


*Stakeholders and business value*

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













