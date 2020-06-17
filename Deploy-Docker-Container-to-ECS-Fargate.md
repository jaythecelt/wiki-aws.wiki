# References

- [Good video on Fargate](https://www.youtube.com/watch?v=fmFlAWtKnGA)

- Flask: https://flask.palletsprojects.com/en/1.1.x/installation/#installation
- [Intro to fargate learnaws.org](https://www.learnaws.org/2018/02/06/Introduction-AWS-Fargate/)

# Configure ECS / Fargate
![](https://raw.githubusercontent.com/jaythecelt/wiki-aws/master/AWS%20ECS%20Objects%20and%20how%20they%20relate%20diagram%20.png?token=AC2WLX24AMMSFMBBLXS4WNS62UT3M)


# From learningaws.org - Intro to Fargate Tutorial
```
mkdir fargate-tutorial
# Make a virtual environment and activate it
python3 -m venv venv
. venv/bin/activate
```
Create requirements.txt with all the dependencies
```
Flask==1.1.2
requests
awscli
```
Install all the dependencies.  
`pip install -r requirements.txt`  

## Building and running the web app  
`mkdir web`    
`cd web`  
Create a file `__init__.py` in ./web:  
```
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, World!'
```
`cd ..`
Create `run.py` to start the server  
```
#!/usr/bin/python
from web import app
app.run(debug=True, host='0.0.0.0', port=8080)
```
To start the server, run the following command in your shell.  
`python run.py`
  
Create the repo (if needed)
```
aws ecr create-repository --repository-name fargate-news-aggregator
```
Login to the repo
```
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 301092224714.dkr.ecr.us-east-1.amazonaws.com
```
Build, tag and push
```
docker build -t fargate-news-aggregator .
docker tag fargate-news-aggregator:latest 301092224714.dkr.ecr.us-east-1.amazonaws.com/fargate-news-aggregator:latest
docker push 301092224714.dkr.ecr.us-east-1.amazonaws.com/fargate-news-aggregator:latest
```
  
- In the console, ECS->Clusters->Get started.  
- In the wizard, 'Configure' a custom container.  
  - Name the container
  - Link to the Image
  - Add a port mapping
- For Task Definition:
  - Change the name
- For Cluster, change the name
- Review and click 'Create'
  
Get the IP for the service:
- ECS->Clusters->Cluster Name->Services tab->Service name->Tasks tab->Task (*not* task name) -> Find Public IP  
- In a browser go to x.x.x.x/8080 (from port mapping)





