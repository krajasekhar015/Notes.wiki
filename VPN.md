Backend servers has no public ip address, so we can connect it through bastion 

<b>How can we connect backend server directly from our browser or local machine?</b> <br>
A) we can connect to backend servers directly through VPN from our local machine 

> OpenVPN is a popular vpn software and cisco is used in companies and openvpn is used in small startup companies

we have already learnt about forward proxy and reverse proxy. Here, VPN comes under forward proxy.
* VPN is used to for securing purpose for companies 
* VPN changes the geolocation 
* User is connecting from his laptop to VPN and can access secure servers where company can monitor our traffic 

If we create VPN in public subnet, then it indicates we are in public subnet. From VPN we can access backend load balancer and backend servers

In generally, we won't create any VPN in companies. There will be a separate team for VPN who will take of the all these things 

**Creating OpenVPN in AWS** <br>
Go to AWS Launch instance 
* Give the name as vpn 
* Search for AMI image - `openVPN Access server community Image-f` 
> AMI -> OpenVPN server is already installed and configured

* `AMI image name = OpenVPN Access server community Image-fe8020db-*`
* launch this ec2 and we need to do little configuration 

**Security Group and rules for VPN** <br>
* We need to create security group and rules for VPN
* vpn accepting connections from public on port-no. 22, 443, 943, 1194 (here 22 is for SSH access and remaining are VPN port numbers)
* backend-load-balancer is accepting connection from vpn with port number 80 
* backend is accepting connection from vpn with port number 22
* backend server is accepting connection from vpn with port number 8080 

Before we are using our own AMI, but now its not our AMI so we have to generate key_pair 
* First we have to create key for openvpn which is mandatory <br>
**command:** `ssh-keygen -f openvpn` 

