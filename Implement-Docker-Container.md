# References
- https://www.ybrikman.com/writing/2015/11/11/running-docker-aws-ground-up/
- https://www.wintellect.com/containerize-python-app-5-minutes/
- https://docs.docker.com/get-started/part2/
- https://forums.aws.amazon.com/thread.jspa?threadID=268484
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html
- https://docs.aws.amazon.com/zh_cn/cli/latest/reference/

# Create development server on EC2
This server is used to develop the docker container and to push it to the repo.

1. Create a t2.micro server on EC2 with an Amazon Linux image.  
   1. Name it Docker Dev Server
   1. Set the security group to allow tcp and ssh traffic
1. SSH into the server
1. Install Docker and start it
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
   1. To set python36 (pip also) as the default: `alternatives --set python /usr/bin/python3.6`  
1. Install flask:  
   - sudo pip install flask

## Create profile for **AWS CLI** on this server
1. `aws configure`
1. Enter the Access Key ID, secret key, region (us-east-1), output format (json)
1. Also see the [AWS CLI Reference](https://docs.aws.amazon.com/zh_cn/cli/latest/reference/)
  
  
# Containerize a python app
1. Make a file called `Dockerfile` ... for example:  
```
FROM python:alpine3.7
COPY . /app
WORKDIR /app
RUN pip install -r requirements.txt
EXPOSE 5000
CMD python ./index.py
```

>Note that FROM directive is pointing to python:alpine3.7. This is telling Docker what base image to use for the container, >and implicitly selecting the Python version to use, which in this case is 3.7. [Docker Hub](https://hub.docker.com/_/python/) has base images for almost all >supported versions of Python. This example is using Python installed on Alpine Linux, a minimalist Linux 
>distro, which helps keep the images for Docker small. Prefer Alpine unless there’s a compelling reason to use another base >image such as Debian Jessie.
  
> Also be sure to have _requirements.txt_ in the directory that contains the names of the required python libraries.  In this example, the file should contain `flask`.




# Build and run the python app
_Run on EC2 Development Server!_
1. Be sure Docker daemon is running:
   - `sudo service docker start`
1. Build the container:
   - `docker build --tag <tag name> .`
1. Run the image as a container:
   - `docker run -d --name <container name> -p 80:5000 <tag name>`
   - The **–name** parameter names the container. 
   - The **-p** parameter maps the host’s port 80 to the containers port of 5000. 
   - The <tag name> refers to the image to run. 
   - After it starts, you should be able to browse to the container using the dev server's ip. 

### Docker commands  
_Run on EC2 Development Server!_
>List containers:           `docker container ls`  
>Stop a running container:  `docker stop <container-name>`  
>Remove a container:        `docker rm <container-name>`  

# Push docker image to a Repo
_Run on EC2 Development Server!_
  
## Create a repo on AWS ECR
1. Console: Simple enough, create and give it a name 
1. CLI:  
  1. `aws ecr create-repository --repository-name <repo name> --region us-east-1 `  
  1. Output:
```
{
    "repository": {
        "registryId": "aws_account_id",
        "repositoryName": "<repo name>",
        "repositoryArn": "arn:aws:ecr:region:aws_account_id:repository/<repo name>",
        "createdAt": 1505337806.0,
        "repositoryUri": "aws_account_id.dkr.ecr.region.amazonaws.com/<repo name>"
    }
}
```  


## Push the Image
1. Tag the image w/the repositoryUri from above  
   1. `docker tag hello-world aws_account_id.dkr.ecr.region.amazonaws.com/<repo name>`
1. Run the aws ecr get-login-password command. Specify the registry URI you want to authenticate to. 
   1. `aws ecr get-login-password | docker login --username AWS --password-stdin aws_account_id.dkr.ecr.us-east-1.amazonaws.com
1. Push the image to Amazon ECR with the repositoryUri value from the earlier step.
   1. docker push aws_account_id.dkr.ecr.region.amazonaws.com/<repo name>

>To delete the repo from CLI: 
>`aws ecr delete-repository --repository-name <repo name> --region us-east-1 --force`







