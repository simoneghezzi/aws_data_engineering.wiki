This course is an AWS intro for technical people.
We will build an employee directory, with the following architecture:

<img width="713" alt="image" src="https://github.com/user-attachments/assets/0e34176d-0737-43b1-8599-991761e06d54" />

First things first, as soon as you create a AWS account, enable MFA for the root user and create other users for your daily tasks, including administrative tasks. Do not use the root user on a daily basis, but only when strictly necessary. This mitigates risk for your account.

IAM users can be grouped into IAM groups; both have IAM policies attached, which define what they can do. 
Applications, such as EC2, can have IAM roles, or like temporary access to something that is revoked after the instance is closed.


