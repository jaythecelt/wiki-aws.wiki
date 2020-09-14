## Reference
- https://medium.com/datadriveninvestor/nginx-server-ssl-setup-on-aws-ec2-linux-b6bb454e2ef2
- [https://aws.amazon.com/premiumsupport/knowledge-center/connect-http-https-ec2/](https://aws.amazon.com/premiumsupport/knowledge-center/connect-http-https-ec2/#:~:text=To%20allow%20traffic%20on%20port,control%20list%20(network%20ACL).&text=For%20HTTP%20traffic%2C%20add%20an,from%20the%20source%20address%200.0.)

# Steps
1. Obtain a domain.
2. Open port 80 for http connection.
3. Open port 443 for SSL or https connection.
4. Obtain an SSL certificate.
5. Downloaded private.key, cert and bundle file.

## 1. Obtain a domain
- Done

## 2 & 3 Open ports for http/https connection
[VPC->Network ACLs](https://console.aws.amazon.com/vpc/home?region=us-east-1#acls)  
  
To allow traffic on port 80 and 443, you must configure the associated security group and network access control list (network ACL).  

**Inbound rules**
```
Rule #	Type	        Protocol	Port Range	Source	        Allow/Deny
100	HTTP (80)	TCP (6)	        80	        0.0.0.0/0	ALLOW
101	HTTPS (443)	TCP (6)	        443	        0.0.0.0/0	ALLOW
102	HTTP (80)	TCP (6)	        80	        ::/0	        ALLOW
103	HTTPS (443)	TCP (6)	        443	        ::/0	        ALLOW
*	ALL Traffic	ALL	        ALL	        ::/0	        DENY
*	ALL Traffic	ALL	        ALL	        0.0.0.0/0	DENY
```
**Outbound rules**
```
Rule #	Type	Protocol	Port Range	Destination	Allow/Deny
100	Custom TCP Rule	TCP (6)	1024-65535	0.0.0.0/0	ALLOW
101	Custom TCP Rule	TCP (6)	1024-65535	::/0	ALLOW
*	ALL Traffic	ALL	ALL	::/0	DENY
*	ALL Traffic	ALL	ALL	0.0.0.0/0	DENY
```

> **Note**: When the previous security group and network ACL example configurations are used together, all internet users can connect to the website. If the website owner or administrator wants to access other websites from the EC2 instance, then the following configurations must be allowed:
>
> - Network ACL outbound rules allowing traffic on port 80 or port 443 to the destination IP address
> - Network ACL inbound rules allowing traffic on ephemeral ports (1024-65535)
> - Security group rules allowing outbound traffic







