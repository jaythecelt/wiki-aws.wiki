# References
- https://docs.aws.amazon.com/zh_cn/cli/latest/reference/

# Create development server on EC2
This server is used to develop the docker container and to push it to the repo.

1. Create a t2.micro server on EC2 with an Amazon Linux image.  
   1. Name it Docker Dev Server
   1. Set the security group to allow tcp and ssh traffic
1. SSH into the server
1. Upgrade pip3
   `sudo -H pip3 install --upgrade pip`
1. Install virtualenv
   `sudo -H pip3 install --upgrade pip`

### Upgrade AWS CLI to V2:
```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```
- Locate the symlink and install paths.

- Use the which command to find the symlink. This shows the path you used with the --bin-dir parameter.

```
$ which aws
/usr/local/bin/aws
```
Use the ls command to find the directory that the symlink points to. This gives you the path you used with the --install-dir parameter.  
```
$ ls -l /usr/local/bin/aws
lrwxrwxrwx 1 ec2-user ec2-user 49 Oct 22 09:49 /usr/local/bin/aws -> /usr/local/aws-cli/v2/current/bin/aws
```
- Delete the two symlinks in the --bin-dir directory. If your user account has write permission to these directories, you don't need to use sudo.
```
$ sudo rm /usr/local/bin/aws
$ sudo rm /usr/local/bin/aws_completer
```
- Delete the --install-dir directory. If your user account has write permission to this directory, you don't need to use sudo.
```
$ sudo rm -rf /usr/local/aws-cli
```

### Install Docker and start it
```
[ec2-user]$ sudo yum update -y
[ec2-user]$ sudo yum install -y docker
[ec2-user]$ sudo service docker start
```
1. Allow ec2-user to run Docker w/o sudo:
   1. `[ec2-user]$ sudo usermod -a -G docker ec2-user`
   1. Log out and back in for this to take effect
1. Info about docker `[ec2-user]$ docker info`
1. Run the hello-world demo:  
`[ec2-user]$ docker run -d -p 80:5000 training/webapp:latest python app.py`
   - You can also use the public ip in the browser.
1. Need to install python3 on the docker dev linux (Amazon Linux uses *yum* as a package manager)
   1. sudo `yum install python36 python36-pip`
   1. `python36`
   1. To set python36 (pip also) as the default: `update-alternatives --install /usr/bin/python python /usr/bin/python3 10`  
1. Install flask:  
   - sudo pip install flask

## Create profile for **AWS CLI** on this server
1. `aws configure`
1. Enter the Access Key ID, secret key, region (us-east-1), output format (json)
1. Also see the [AWS CLI Reference](https://docs.aws.amazon.com/zh_cn/cli/latest/reference/)



