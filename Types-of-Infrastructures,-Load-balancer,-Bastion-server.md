we have two types of infrastrures

**1. Project infra:** It is compared as basement of the house (rare changes) <br>
**2. Application infra:** Rooms and walls (yes, they can change) 

## Project Infrastructure
* `VPC` -> It will not change frequently 
* `security groups` -> SG may not change only the rules might change
* `Bastion host` -> No frequent changes -> it is static 
* `Databases` -> No frequent changes -> rarely after years it will get updated 
* `Load balancer` -> No frequent changes 

These all are mandatory to run any application and these all are comes under project infra

## Application Infrastructure
* ec2 instances 
* target groups 

These are all may change when version of packages might change in application infra

## Load Balancer
In AWS, the first request we will get to load balancer (Port-no.80 for HTTP and Port-no.443 for HTTPS)
* Request comes to frontend-load-balancer where we need to open port-no.80 for frontend-load-balancer servers
* From frontend-load-balancer, request goes to frontend-server. Here, port-no.80 will be opened. (i.e., Here frontend-server will accepts requests from load-balancer only on port-no.80)
* From frontend-server, request goes to backend-load-balancer.
    * Frontend-load-balancer is internet facing which will accepts request from public. Whereas, backend-load-balancer is not internet facing. It is private. Here, backend-load-balancer accepts requests from port-no.80
* From backend-load-balancer, request goes to backend-server. Here, the backend-server accepts traffic from backend-load-balancer only on port-no.8080
* From backend-server, request goes to RDS. Here, RDS will accepts requests from backend-server only on port-no. 3306.
    * Here, we don't know the load-balancer in RDS, internally RDS having load-balancers and AWS will takecare of it. 

## Bastion Server
When we need to troubleshoot the servers, we will connect to bastion server and from there we will access the servers and only company employees will use this (bastion server is hosted by employees)

* bastion server connects to frontend server on port-no.22 and 80 
* bastion server connects to backend load balancer on port-no.80 
> Aws will not give access to load-balancers on port-no.22 (Completely it will be managed by AWS) <br>
* bastion server connects to backend server on port-no.8080 and 22
* bastion server connects to RDS DB on port-no.3306

## Components of Load Balancing
* Load Balancing (team lead) --> Distributing load to target group
* Target Group (team) --> A group of servers (servers are referred as members)
* Listener (team lead phone number) --> Here, Load-balancing listening to particular port.no
* Rules --> we have two conditions in rules. They are `host-path` and `context-path`

**1. host path**
* Suppose, Business analyst gets work from client. BA should analyze the work and gives to Architect 
* Architect assigns to (here architect assumed as load-balancer)
     * backend team -> backend LB (Backend Team lead) 
     * frontend team -> frontend LB (frontend team lead) 
     * database team -> database team lead 

*Example:* 

`backend.daws81s.online` --> When someone requests this domain, then it will goes to backend load balancer <br>
`frontend.daws81s.online` --> When someone requests this domain, then it will goes to frontend load balancer

There are three types of load-balancers in AWS: They are
1. Classic Load Balancer
2. Application Load Balancer (It works on networking Layer 7)
3. Network Load Balancer.

Here we are creating application load balancer.

**2. context path**

The path after `/` is called context path 

*Example:*

`daws81s.online/backend` --> here it refers to backend load balancer <br>
`daws81s.online/frontend`--> here it refers to frontend load balancer

We can make use of host path or context path for load balancer.