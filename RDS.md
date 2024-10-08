## stateful vs stateless

*stateful:* which has state, i.e data -> It has the data which is crucial when if server crashes <br>
*stateless:* which don't have state -> it doesn't have any data which it has code to connect the database 

* So, stateful applications have data which is very crucial and stateless applications don't have any data but contains some code to connect to database.
* Stateless applications can restore easily but stateful applications there may be some problems.

<b> Database server <br>

* `backup`: We have to take the daily backup (Hourly, Daily, Weekly)
* `restore check`: We need to check whether the backup data will be restored or not
* `storage increment`: We need to check storage increment frequently, if database storage is full then we have to increase the storage for database
* `load-balancing`: If in case, database has only one server and many user are connecting then database may not work perfectly. So, we need to create multiple databases and add load-balancing in between them
* `upgrade`: We need to upgrade to the latest version
* `Data Replication:` Suppose database-1 is connected to applications and database-2 is not connected to applications, but replicate data from database-1
   * DB1 is in Hyderabad and DB2 is in Mumbai then if in case, any natural disaster occurs in Hyderabad, then the database replicates to DB2 which is in Mumbai location, we access from Mumbai region 

So, stateful applications are always different from stateless applications

---
## RDS
RDS stands for Relational Database Service. RDS makes it easier to setup, operate and scale a relational database in cloud. Here, like load balancing, auto storage increment, backups/snapchats etc will be taken care by RDS.

Database will be created in RDS but not in EC2 instances.

<b>Manual creation of database in RDS <br> 
1. open RDS in AWS 
2. databases -> click on create databases 
3. engine type -> select MySQL 
4. version --> 8.0.39 (our wish) -> enable RDS extended support may cost consuming 
5. templates -> free tier 
6. Database name -> expense 
7. credentials -> username -> root and password -> ExpenseApp1
8. DB instance_type -> db.t3.micro 
9. Storage type -> General purpose SSD and allocated storage 20 
10. storage autoscaling -> upto 1000 it maximizes the storage 
11. connectivity -> select don't connect now to EC2 instances 
12. VPC -> expense-dev 
13. DB subnet group -> expense-dev (it can keep in any DB subnet either DB1 or DB2)
14. Public access -> it is usually "No" but practice purpose we are using "yes" -> If it is yes also, we can restrict in security group  
15. existing security group -> select your security group ->expense-dev-mysql 
16. Availability zone -> us-east-1a 
17. 3306 port number -> default 
18. Don't click on enable enhanced monitoring. becoz it charges cost 
19. In database options -> Initial database name -> transactions (it creates the transactions schema)
20. Don't click on enable automated backups becoz it charges the cost 
21. click on enable encryption and select all the logs(audit log, error log, general log, and slow query log)
22. Enable auto minor version upgrade -> eg: 8.0.35 --> 8.0.36 -> This we can update, we don't get any problem -> not mandatory ->  but we cannot upgrade from 8.0.35 to 9.0 
23. maintenance window -> No preference 
24. click on database 

> If any changes in modules, we have to inititiate with upgrade `terraform init -upgrade` and it takes the new features after updating the modules  

Now we are going to create the same process with terraform by using RDS open source module 
* we connect to database through bastion server

Here our domain `mysql.daws81s.online` points to `end point of database` in RDS

we will get `connectivity end-point` after creation of database 
* Our Domain: `mysql-dev.daws81s.fun`
* Connectivity end-point: <br>
`expense.cbuo0qgwc8jq.us-east-1.rds.amazonaws.com` (for dev environment) <br>
`expense.cbuo0qgwc8jq.us-east-1.rds.amazonaws.com` (for prod environment) 

> whenever we are in cloud, no one creates database in Ec2 instance, we will create and use in RDS service 

<b>snapshot/backup <br>
* Whenever we destroy database, it will take a final snapshot (backup) and will be attached to VPC
* Since snapshot is getting attached to vpc, we cannot remove vpc
> In general, we won't remove vpc in companies. For practice purpose we are removing.
* So, `skip_final_snapshot = true` should be specified so that it won't take final snapshot of database

> <b>Interview Question </b> <br>
Whenever interviewer asks about RDS, we shouldn't say that database will be created in ec2 instances. We need to say, we have dedicated RDS where we have automatic enabled monitoring, automatic storage enabled, automatic snapshots are also enabled and auto-minor version upgrade enabled.




