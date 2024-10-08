## Load Balancing
<b> Definition: </b><br>
`Load balancing is the process of distributing incoming network traffic across multiple servers. This ensures no single server becomes overwhelmed, improving reliability and responsiveness.`<br>

*Example:*<br>
Delivery Manager gets work from client
work --> UI Work --> UI team lead --> team members <br>
Backend Work --> Backend team lead --> team members <br>
who is available to work, team lead will assign <br>

*comparision:*<br>

* target group --> team
* load balancer --> team lead
* servers --> members
* health check --> who is available (before assigning server we will check the health of the server whether they are working or not)
* listeners and rules --> UI team lead is listening for UI work, backend team lead is listening for backend work
    * Backend port-no.8080 and frontend port-no.80 -> servers are listening on these port. If backend server is running we can hit that on 8080, if not running we can't hit

*Now let us see with example:*

<b>Creating Servers (Members) <br>

1. create two servers (ec2-instances) -> servers are nothing but team members -> name it as nginx 
2. AMI - redhat 
3. instance_type - t3.micro 
4. without key pair 
5. Give the deafult security group name -> allow-everything
6. user_data <br>
	#!/bin/bash <br>
	dnf install nginx -y <br>
	rm -rf /usr/share/nginx/html/index.html <br>
	echo "I am from nginx server" > /usr/share/nginx/html/index.html <br>
	systemctl start nginx <br>
	
<b>Creating Target Group (Team) <br>
1. Load balancing -> target group 
2. click on create target group 
3. select the instances 
4. target group name -> nginx and port number - 80 
5. select default VPC 
6. health checks - HTTP and health check path -> /  (eg.,http://3.94.106.200/ --> 2XX -> success response )
7. health threshold - if two requests continuosly is in success rate then we consider as Healthy threshold and it is success --> 2
8. if two requests continuosly is in failure rate then we consider as Unhealthy threshold and it is failure --> 2 
9. Timeout --> It has to response withinn seconds -> 5 
10. Interval -> for every 10 sec load balancer will check if it is healthy or not
11. success code -> 200-299
12. click on next 
13. select the available instances -> nginx and port 80
14. click on include as pending below 
15.  click on target group 

-> this is like forming a team with the name nginx and added two team members <br>
-> we have done health check configuration 

So, now we need one team leader. Now we are assiging team leader to the team 

1. load balancing -> load balancer 
2. click on application load balancer 
3. load balancer name -> nginx 
4. It has atleast two availablility zones -> us-east-1a and us-east-1b 
5. select security group -> allow-all 
6. Listerner port number is 80 and target group is nginx 
7. click on create load balancer 

<b> How it is getting response? <br>

First Load balancer --> It will go to listener -> port number: 80 -> default rule is to send nginx deirectly -> suppose we have two instances -> load balancer will check which instance is healthy -> if two instances are in healthy state it select randomly 1 server 

---
## Auto-Scaling <br>
`Auto scaling automatically adjusts the number of active servers (or instances) in response to current demand. This ensures optimal resource utilization and cost efficiency.` <br>

*Example:*

Two members -> 16 hrs work <br>
If in case they are assigned for 30 hrs work -> exhausted and no proper results -> then reach out to HR and ask for recruiting a new member --> add them to our team 

Job description -> launch template(options to create server) --> place them inside target group 

If CPU utilization increases 75% -> then we have to assign the work only for 6 hrs 

-> If no.of requesting are increased then auto-scaling is used 


  