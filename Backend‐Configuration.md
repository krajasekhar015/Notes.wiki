There are two approaches to create backend.

## First Approach

* Create ec2 instance 
* Configure with backend

**If there is a new version**

We connect to all the instances using ansible and run the playbook 
* Stop the server 
* Remove old code 
* Download new code 
* Restart the server 

**If there is traffic increase**
* Create ec2 instance 
* Configure with backend 

> Every time, creating new server and configuring with backend takes max 5 mins of time and we have downtime also

## Second Approach

* Create ec2 instance 
* Configure using ansible
    * You should have playbooks ready
    * Remote Provisioner
    * Terraform variables --> Shell --> ansible
    * ansible-pull 
* Stop the instance 
* Take AMI and delete instance
* Create Launch Template (We provide AMI, Network, SG etc.,)
* Create Target Group
* Create Auto-scaling group using launch template and place them in target group
    * Here, launch template is the input for auto-scaling 
* Create Auto-scaling Policy
* Create ALB Rules

R53 --> ALB --> Listener(80,443) --> Rule(host based routing) --> target group --> Instance

> when traffic increase auto-scaling takes care everything and use AMI to add the servers 