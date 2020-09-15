## Reference
- https://medium.com/datadriveninvestor/nginx-server-ssl-setup-on-aws-ec2-linux-b6bb454e2ef2
- [https://aws.amazon.com/premiumsupport/knowledge-center/connect-http-https-ec2/](https://aws.amazon.com/premiumsupport/knowledge-center/connect-http-https-ec2/#:~:text=To%20allow%20traffic%20on%20port,control%20list%20(network%20ACL).&text=For%20HTTP%20traffic%2C%20add%20an,from%20the%20source%20address%200.0.)

# Steps
1. Open port 80 for http connection.
2. Open port 443 for SSL or https connection.
3. Obtain an SSL certificate from Certbot.


## 1 & 2 Open ports for http/https connection

To allow traffic on port 80 and 443, you must configure the associated security group and network access control list (network ACL).  

### Security Group
_Find the security group from the EC2 Instances console._  

**Inbound Rules**  
```
Type    Protocol Port range   Source           Description - optional
HTTP	TCP	  80	       0.0.0.0/0	-
HTTP	TCP	  80	       ::/0	        -
SSH	TCP	  22	       0.0.0.0/0	-
HTTPS	TCP	  443	       0.0.0.0/0	-
HTTPS	TCP	  443	       ::/0	        -
```

**Outbound Rules**  
```
Type           Protocol   Port range   Source  
All traffic	All	   All	        0.0.0.0/0
```  

### Network ACLs  
[Console: VPC->Network ACLs](https://console.aws.amazon.com/vpc/home?region=us-east-1#acls)  

**Inbound rules**
```
Rule #	Type	        Protocol	Port Range	Source	        Allow/Deny
100	HTTP (80)	TCP (6)	        80	        0.0.0.0/0	ALLOW
101	HTTPS (443)	TCP (6)	        443	        0.0.0.0/0	ALLOW
102	HTTP (80)	TCP (6)	        80	        ::/0	        ALLOW
103	HTTPS (443)	TCP (6)	        443	        ::/0	        ALLOW
104     SSH (22)        TCP (6)         22              0.0.0.0/0       ALLOW  <--- Needed for SSH access to server
105     ALL Traffic     ALL             ALL             0.0.0.0/0       ALLOW  <--- Needed to allow replies from http requests on this server
*	ALL Traffic	ALL	        ALL	        ::/0	        DENY
*	ALL Traffic	ALL	        ALL	        0.0.0.0/0	DENY
```
**Outbound rules**
```
Rule #	Type	        Protocol	Port Range	Destination	Allow/Deny
100	Custom TCP Rule	TCP (6)		1024-65535	0.0.0.0/0	ALLOW
101	Custom TCP Rule	TCP (6)		1024-65535	::/0		ALLOW
*	ALL Traffic	ALL		ALL		::/0		DENY
*	ALL Traffic	ALL		ALL		0.0.0.0/0	DENY
```

> **Note**: When the previous security group and network ACL example configurations are used together, all internet users can connect to the website. If the website owner or administrator wants to access other websites from the EC2 instance, then the following configurations must be allowed:
>
> - Network ACL outbound rules allowing traffic on port 80 or port 443 to the destination IP address
> - Network ACL inbound rules allowing traffic on ephemeral ports (1024-65535)
> - Security group rules allowing outbound traffic


## 3. Obtain an SSL certificate from Certbot.
  
Go to [https://certbot.eff.org/](https://certbot.eff.org/) and follow the instructions there.  You have the option for certbot to automatically install and configure your nginx instance for you.  In my case, nginx on ubuntu 18.0.4.  
Here is the result:  
```
Deploying Certificate to VirtualHost /etc/nginx/sites-enabled/default.conf
Redirecting all traffic on port 80 to ssl in /etc/nginx/sites-enabled/sowega.accessmecare.com
Redirecting all traffic on port 80 to ssl in /etc/nginx/sites-enabled/default.conf

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Congratulations! You have successfully enabled https://sowega.accessmecare.com
and https://www.accessmecare.com
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/sowega.accessmecare.com/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/sowega.accessmecare.com/privkey.pem
   Your cert will expire on 2020-12-13. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot again
   with the "certonly" option. To non-interactively renew *all* of
   your certificates, run "certbot renew"
 - Your account credentials have been saved in your Certbot
   configuration directory at /etc/letsencrypt. You should make a
   secure backup of this folder now. This configuration directory will
   also contain certificates and private keys obtained by Certbot so
   making regular backups of this folder is ideal.

```

## Route http traffic to https
https://serversforhackers.com/c/redirect-http-to-https-nginx

## Fix routes for Angular
In `.../sites-available/default.conf` be sure to have this in the main server block.  Needed to fix routes issue with Angular: 
```
    location / {  # This is needed for Angular!
            # First attempt to serve request as file, then
            # as directory, then fall back to the home page.
            try_files $uri $uri/ /index.html;
    }
```





