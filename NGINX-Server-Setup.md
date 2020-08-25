# Setup an EC2 nginx server

https://www.nginx.com/blog/setting-up-nginx  
https://phoenixnap.com/kb/nginx-start-stop-restart  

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
1. Edit `/etc/nginx/conf.d/default.conf` to point to `/var/www/<site-name>` (see example below)
1. Edit `/etc/nginx/sites-enabled/default` to point to `/var/www/<site-name>`  (see example below)
1. After updates are done, reload: `sudo systemctl reload nginx`
  

### /etc/nginx/conf.d/default.conf should look like this:
> ```
> server {
>     listen       80;
>     server_name  localhost;
>
>     #charset koi8-r;
>     #access_log  /var/log/nginx/host.access.log  main;
>
>     location / {
>         root   /var/www/<site-name>;
>         index  index.html index.htm;
>         try_files $uri $uri/ /index.html;
>     }
>
>     #error_page  404              /404.html;
>
>     # redirect server error pages to the static page /50x.html
>     #
>     error_page   500 502 503 504  /50x.html;
>     location = /50x.html {
>         root   /var/www/<site-name>;
>     }
>
>     # proxy the PHP scripts to Apache listening on 127.0.0.1:80
>     #
>     #location ~ \.php$ {
>     #    proxy_pass   http://127.0.0.1;
>     #}
>
>     # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
>     #
>     #location ~ \.php$ {
>     #    root           html;
>     #    fastcgi_pass   127.0.0.1:9000;
>     #    fastcgi_index  index.php;
>     #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
>     #    include        fastcgi_params;
>     #}
>
>     # deny access to .htaccess files, if Apache's document root
>     # concurs with nginx's one
>     #
>     #location ~ /\.ht {
>     #    deny  all;
>     #}
> }
>
> ```
  
> ### /etc/nginx/sites-enabled/default should look like this:
> ```
> # Default server configuration
> #
> server {
>         listen 80 default_server;
>         listen [::]:80 default_server;
>
>         root /var/www/<site-name>;
>
>         # Add index.php to the list if you are using PHP
>         index index.html index.htm index.nginx-debian.html;
>
>         server_name _;
>
>         location / {
>                 # First attempt to serve request as file, then
>                 # as directory, then fall back to displaying a 404.
>                 try_files $uri $uri/ =404;
>         }
> }
>
> ```



