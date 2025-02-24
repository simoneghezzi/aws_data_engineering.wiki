This course is an AWS intro for technical people.
We will build an employee directory, with the following architecture:

<img width="713" alt="image" src="https://github.com/user-attachments/assets/0e34176d-0737-43b1-8599-991761e06d54" />  

First things first, as soon as you create a AWS account, enable MFA for the root user and create other users for your daily tasks, including administrative tasks. Do not use the root user on a daily basis, but only when strictly necessary. This mitigates risk for your account.

**IAM users** can be grouped into **IAM groups**; both have **IAM policies** attached, which define what they can do. However, it is best practice to **assign policies to groups and not to single users**.
Applications, such as EC2, can have **IAM roles**, like temporary access to a defined set of set of IAM policies, which will be revoked  after a defined period of time, i.e. when the task or project is complete. These roles allow an app to access S3 or a database, or a user to kind of bypass the login step when logging in from another AWS cloud.


