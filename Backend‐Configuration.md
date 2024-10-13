* There are two approaches to create backend.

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
* Create Target Group
* Create Launch Template (We provide AMI, Network, SG etc.,)
* Create Auto-scaling group using launch template and place them in target group
    * Here, launch template is the input for auto-scaling 
* Create Auto-scaling Policy
* Create ALB Rules

R53 --> ALB --> Listener(80,443) --> Rule(host based routing) --> target group --> Instance

> when traffic increase auto-scaling takes care everything and use AMI to add the servers 

---
## VM based vs containers
* The usage of ansible has became less after containers has came to picture.
* Ansible became less in application level, but in administration level we are still using ansible to configure servers
* we can say in interview that we have some VM based applications and some container based applications. Ansible is the only option when for VM based applications to configure servers.

To check the health status of the instance, use the command `curl -I localhost:8080/health`

---
## Rolling Update
suppose 4 instances are running and in this 50% of instances should be in up (in 4 instances, 2 instances must be up) 

When new version has to come and then we have two options 

1. stop all the backend services in all instances and update the application using ansible 
2. create one new instance using new version, once this is up, delete one old instance 
      * create second instance and delete one more old instance
      *	create third instance and delete one more old instance
      * create fourth instance and delete one more old instance
Here, second approach is a zero downtime 

* If launch template is changed which indicates we got a new version 
* When a new version is come up then slowly we have to update the auto-scaling 
* Whenever we get the new instances, launch template gets update and if launch template gets updated then it refresh the auto-scaling


