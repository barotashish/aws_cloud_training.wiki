### Please read all 19 points very carefully before you start creating new VPC in your AWS account:

1. Whenever you create new AWS Free Tier account, 1 VPC is created for your account

2. This VPC is known as **“Default VPC”** (We should rename it, as by default it is not updated, check in your AWS Management console) 

3. There will be `**1 default VPC in every region**` (We can check in AWS Management console) 

4. As we know that, in Networking every device required 1 IP address to communicate with other device or services - Each VPC in AWS account has **pool of IP addresses**

5. In AWS, we have multiple (different) AZs in 1 Region. Min 2 AZ / region – It can go upto 6 as of today e.g., North Virginia (Sep-2021)

6. All AZs are interconnected with low latency network, and they are far away from each by few hundred miles

7. Always Keep In Mind -  **Availability Zone (AZ)  =  Physical Data Center**

8. If 1 AZ fails due to any reason, the other AZ will support Infrastructure (HA Concept)

9. VPC is logical entity which will be **span across all AZs in particular AWS Region**

10. When we create / use subnet for creating new EC2, it will be used from particular AZ – as Subnet can be used / created by particular AZ only

11. **Subnet can’t spread across the AZs** 

12. We can create **multiple VPCs in single AWS account** 

13. Once we create VPC with some IP address range, we can’t change IP range later 

14. Either delete that VPC and create new one with specific desired CIDR IP range

15. VPC is **FREE service by AWS** 

16. VPC is one of the foundational services which is used by many different AWS Services e.g, EC2, RDS, EFS etc 

17. VPC is created with almost same concepts as we design and configure our on-premises networking – Routers, Switches, LAN Cabling, Firewalls, Storage devices

18. Please never delete your “default VPC” as a newbie – instead of it, just create another new VPC if required 

19. **We cannot launch new EC2, RDS instances without VPC**
