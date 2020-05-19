# Setup an EC2 nginx server

Follow instructions at 


1. Create a server on EC2, either in the default VPC or create a new VPC.
   1. Use t2.medium and Ubuntu 18.  t2.medium is needed for Angular
   1. Be sure to allow traffic to the server by adding inbound rules under 'Configure Security Group':
      1. SSH   port 22 CIDR: 0.0.0.0/0, ::/0
      1. http  port 80 CIDR: 0.0.0.0/0, ::/0
      1. https port 443 CIDR: 0.0.0.0/0, ::/0
1. SSH into the server:
   1. The key .pem file must not be publicly accessible.  Use `chmod 400 <file.pem>` 
   1. ex: `ssh -i "nginx_key.pem" ubuntu@ec2-54-173-109-254.compute-1.amazonaws.com`
   1. Default user is `ubuntu`
1. [Install NGINX](https://www.nginx.com/blog/setting-up-nginx/#Installing-NGINX-Software)
1. Create root folder for the server
   1. `sudo mkdir /var/www/<appname>`
   1. Change root folder in `/etc/nginx/conf.d/default.conf`
1. Note that a proxy service is not needed.


