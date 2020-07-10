# Examples

## Dockerfile
```
FROM python:alpine3.7

ADD ingest-org-data-source-task.py /home/ingest-org-data-source-task.py
ADD requirements.txt /requirements.txt

RUN apk update
RUN apk add make automake gcc g++ subversion python3-dev
RUN pip install -r requirements.txt
RUN pip install numpy
RUN pip install pandas==0.24.1

CMD ["/home/ingest-org-data-source-task.py"]
ENTRYPOINT ["python"]
```

## requirements.txt
```
flask
simplejson
boto3
```


***


### Create the repo
```
aws ecr create-repository --repository-name org-etl-ingest-repo --region us-east-1

{
    "repository": {
        "repositoryArn": "arn:aws:ecr:us-east-1:350524609701:repository/org-etl-ingest-repo",
        "registryId": "350524609701",
        "repositoryName": "org-etl-ingest-repo",
        "repositoryUri": "350524609701.dkr.ecr.us-east-1.amazonaws.com/org-etl-ingest-repo",
        "createdAt": "2020-07-08T19:52:22+00:00",
        "imageTagMutability": "MUTABLE",
        "imageScanningConfiguration": {
            "scanOnPush": false
        }
    }
}
```
## Example commands
### Build the image
```
docker build -t org-etl-ingest .
```
### Tag the image
```
docker tag org-etl-ingest 350524609701.dkr.ecr.us-east-1.amazonaws.com/org-etl-ingest-repo
```
### get-login-password
```
docker login -u AWS -p $(aws ecr get-login-password --region us-east-1) 350524609701.dkr.ecr.us-east-1.amazonaws.com
```
### Push the image
```
docker push 350524609701.dkr.ecr.us-east-1.amazonaws.com/org-etl-ingest-repo
```
```
Container name:  org-etl-ingest-container
Image: 350524609701.dkr.ecr.us-east-1.amazonaws.com/org-etl-ingest-repo

Task Def: org-etl-ingest-task-def
Task Execution Role: ecsTaskExecutionRole

Service name: org-etl-ingest-container-service

Cluster: default
```








***


## Python  ingest-org-data-source-task.py
```
import boto3
import json
import os
import csv
import codecs
import pandas as pd
import io
import s3fs
import time
import datetime
import simplejson
from boto3.dynamodb.conditions import Key, Attr
import traceback
import sys

#==============================================================================#
#                                                                              #
#                             Classes                                          #
#                                                                              #
#==============================================================================#

class CsvFile:
  def __init__(self, fullPath, bucket, filename):
    self.fullPath = fullPath
    self.bucket = bucket
    self.key = filename

class AwsClients:
  # sqs = session.client('sqs',  region_name='us-east-1')
  # log = session.client('logs', region_name='us-east-1')
  # dynamodb = session.resource('dynamodb', region_name='us-east-1')
  # fs = s3fs.S3FileSystem(anon=False,
  #                     key=credentials['AccessKeyId'],
  #                     secret=credentials['SecretAccessKey'],
  #                     token=credentials['SessionToken'])

  sqs = boto3.client('sqs',  region_name='us-east-1')
  log = boto3.client('logs', region_name='us-east-1')
  dynamodb = boto3.resource('dynamodb', region_name='us-east-1')
  fs = s3fs.S3FileSystem(anon=False)




#==============================================================================#
#                                                                              #
#                             SQS Queue Management                             #
#                                                                              #
#==============================================================================#

def getCsvFileFromQueue():
  global MessageWaitSeconds

  # ------------------------------------------- #
  # Get a message from the queue                #
  # ------------------------------------------- #
  resp = AwsClients.sqs.receive_message(
      QueueUrl=SQS_QUEUE_URL,
      MaxNumberOfMessages=1,
      WaitTimeSeconds=MessageWaitSeconds
  )
  logEvent(f"Got a message: {resp}")
  MessageWaitSeconds = SUBSEQUENT_MESSAGE_WAIT_SECONDS
  # ------------------------------------------- #
  # Validate queue contents and get the message #
  # ------------------------------------------- #
  # Check for empty queue...
  if 'Messages' not in resp.keys():
    logEvent("No messages left in the queue")
    return None
  try:
    bodyStr = resp['Messages'][0]['Body']
    print(bodyStr)
  except (KeyError, IndexError):
    logEvent("ERROR: Key Error or Index Error in message")
    return None

  logEvent(f"Message Body from SQS Queue: {bodyStr}")

  msgId = resp['Messages'][0]['MessageId']
  msgHandle = resp['Messages'][0]['ReceiptHandle']
  # --------------------------------------------- #
  # Parse message body to get csv file attributes #
  # --------------------------------------------- #
  csvFile = None
  try:
    # Iterate through resources array to find the S3 object
    d = simplejson.loads(bodyStr)
    for r in d['detail']['resources']:
      if r['type']=='AWS::S3::Object' :
        path = r['ARN'].split('arn:aws:s3:::',1)[1]
        s = path.split('/',1)
        csvFile = CsvFile(fullPath=path, bucket=s[0], filename=s[1] )
        break
  except Exception as e:
    logEvent(f"ERROR: Could not parse message Body: {bodyStr}")
    trace = traceback.format_exception(None, e, e.__traceback__)
    logEvent(f"{trace}")


    csvFile = None
  # -------------------------------------------- #
  # Delete the SQS Message                       #
  # -------------------------------------------- #
  try:
    resp = AwsClients.sqs.delete_message(
        QueueUrl=SQS_QUEUE_URL,
        ReceiptHandle=msgHandle
    )
  except SQS.Client.exceptions.InvalidIdFormat:
    logEvent(f"ERROR: InvalidIdFormat exception when deleting message from queue {SQS_QUEUE_URL}. MessageId:{msgId} ReceiptHandle: {ReceiptHandle}")
  except SQS.Client.exceptions.ReceiptHandleIsInvalid:
    logEvent(f"ERROR: ReceiptHandleIsInvalid exception when deleting message from queue {SQS_QUEUE_URL}. MessageId:{msgId} ReceiptHandle: {ReceiptHandle}")
  finally:
    return csvFile



#==============================================================================#
#                                                                              #
#                             processCsvFile(...)                              #
#                                                                              #
#==============================================================================#

def processCsvFile(csvFile=None):

  if csvFile is None:
    logEvent(f"ERROR - processCsvFile required parameter is None")
    return None

  bucketName = csvFile.bucket
  keyName    = csvFile.key

  logEvent(f"---- Processing {bucketName}/{keyName} ----")

  etlTime = int(time.time())
  etlTimestampStr = datetime.datetime.fromtimestamp(etlTime).isoformat()

  # Determine the table to store the data
  if 'TaxExemptWorld' in keyName:
    logEvent(f"Processing a TaxExemptWorld file: {keyName}")
    etlTable = AwsClients.dynamodb.Table(TAX_EXPEMPT_WORLD_ETL_TABLE)
  elif 'PolicyMap' in keyName:
    logEvent(f"Processing a PolicyMap file: {keyName}")
    etlTable = AwsClients.dynamodb.Table(POLICY_MAP_ETL_TABLE)
  else:
    logEvent(f'Error: S3 object {bucket}/{keyName} not supported')
    logSendEvents()
    return {
      'statusCode': 501,
      'body': f'Error: S3 object {bucket}/{keyName} not supported'
    }
  try:
    fs = AwsClients.fs

    with fs.open('s3://{}/{}'.format(bucketName, keyName),
                mode= 'r',
                block_size= 5000000
                ) as f:


      logEvent(f'Opened {bucketName}/{keyName} for ETL')

      reader = pd.read_csv(f,
                          keep_default_na=False,
                          iterator=True,
                          chunksize=3    # When chunksize is specified,
                          )               # returns an iterable TextFileReader object

      for chunk in reader: # chunk is a dataframe of chunksize rows.
        for dfRow in chunk.to_dict(orient='records'):
          logEvent(f'Read from {keyName}: {dfRow}')
          etlDict = dfRow
          etlDict['ETLTime'] = etlTime
          etlDict['ELTTimestamp'] = etlTimestampStr

          # Clean up the column headings
          for key in dfRow:
            key = key.strip()

          # Persist new organization record #
          r = put_org_data_row(etlDict, table=etlTable)
          s = r['ResponseMetadata']['HTTPStatusCode']
          logEvent(f'put_org_data_row result: {s}')

          # Update the organizationList table
          r = updateOrganizationList(etlDict)
          s = r['ResponseMetadata']['HTTPStatusCode']
          logEvent(f'updateOrganizationList result: {s}')

          # Add a message to the work queue for org-etl-update
          id = etlDict['EmployerIdentificationNumber']
          msgDict = {"id": id, "etlTimeStamp": etlTimestampStr}
          msgBody = simplejson.dumps(msgDict)
          logEvent(f'Sending to SQS- id:{id} msg:{msgBody}')
          r = AwsClients.sqs.send_message(
              QueueUrl='https://sqs.us-east-1.amazonaws.com/350524609701/organization-etl-update.fifo',
              MessageBody=msgBody,
              MessageGroupId='org-etl-update'
          )
          # Log the queue response
          s = r['ResponseMetadata']['HTTPStatusCode']
          logEvent(f'Response from SQS: {s}')
    fs.close()
  except:
      logEvent(f"ERROR - Could process file {bucketName, keyName} ")
      return None

  return {
          'statusCode': 200,
          'body': 'ETL successful'
         }

#==============================================================================#
#                                                                              #
#                             Data Store Functions                             #
#                                                                              #
#==============================================================================#
def put_org_data_row(ddbJson, table=None):
  if not table:
    table = AwsClients.dynamodb.Table(ORGANIZATION_TABLE)

  response = table.put_item(Item=ddbJson)

  return response

def get_org_data_row(id=None, table=None):
  if not table:
    table = AwsClients.dynamodb.Table(ORGANIZATION_TABLE)

  try:
    org = table.query(KeyConditionExpression= Key('ein').eq(id) )
  except Exception as e:
    logEvent(f'Exception: {e}')
    raise e

  logEvent(f'get_org_data_row count: ' + org['count'])
  logSendEvents()
  return org['Items'][0]


def get_organizationList(table=None):
    if not table:
        table = AwsClients.dynamodb.Table(ORGANIZATION_LIST_TABLE)

    rs = table.scan()
    return rs['Items']

def updateOrganizationList(org):
    orgListList = get_organizationList() # Read the table into a list

    # Iterate over the dict to fill the orgListDict
    orgListDict = {}
    for r in orgListList:
      orgListDict[r['id']] = r

    # Add the organization to the organization list, if not there already.
    if org['EmployerIdentificationNumber'] in orgListDict:
      id = org['EmployerIdentificationNumber']
      if orgListDict[id]['status']=='Active':
        status = "HasUpdates"
      else:
        status = orgListDict[id]['status']
    else:
      status = 'New'

    # gather other data for organization list table
    id = org['EmployerIdentificationNumber']
    name = org['OrganizationName']
    county = org['County']
    state  = org['State']
    orgListItem = {"id":id, "name": name, "county": county, "state":state, "status": status}
    table = AwsClients.dynamodb.Table(ORGANIZATION_LIST_TABLE)
    return table.put_item(Item= orgListItem)





#==============================================================================#
#                                                                              #
#                             Log Utils                                        #
#                                                                              #
#==============================================================================#

def logEvent(msg):
  global eventMessageList
  timestamp = int(round(time.time() * 1000))
  e = {'timestamp': timestamp, 'message':msg}
  eventMessageList.append(e)
  print(f"Log: {e}")

def logSendEvents():
  global eventMessageList
  global nextSequenceToken
  global LogStream

  if LogStream is None:
    LogStream = f'{round(time.time()*1000)} {LOG_STREAM_NAME}'
    AwsClients.log.create_log_stream(logGroupName=LOG_GROUP, logStreamName=LogStream)
    nextSequenceToken = '0'

  response = AwsClients.log.put_log_events(
      logGroupName=LOG_GROUP,
      logStreamName=LogStream,
      sequenceToken= nextSequenceToken,
      logEvents=eventMessageList
    )

  nextSequenceToken = response['nextSequenceToken']


#==============================================================================#
#                                                                              #
#                             Main                                             #
#                                                                              #
#==============================================================================#

def main():
  logEvent(f"==== Start {MODULE_NAME} ====")
  csvFile = getCsvFileFromQueue()
  fileCount = 0
  # Typically expect only one message, but processes multiples just in case
  while csvFile is not None:
    fileCount += 1
    logEvent(f"Found csvFile: {csvFile.fullPath}  {csvFile.bucket}  {csvFile.key}")
    processCsvFile(csvFile)
    csvFile = getCsvFileFromQueue()

  if fileCount==0:
    logEvent(f"ERROR: Task invoked, but no SQS messages found after {INITIAL_MESSAGE_WAIT_SECONDS} seconds")
  logEvent(f"Processed {fileCount} file(s).  {MODULE_NAME} Done.")
  logSendEvents()

#==============================================================================#
#                                                                              #
#                             Module Start                                     #
#                                                                              #
#==============================================================================#

ORGANIZATION_LIST_TABLE = 'organizationList'
TAX_EXPEMPT_WORLD_ETL_TABLE = 'organizations-tax-exempt-world-etl'
POLICY_MAP_ETL_TABLE = 'organizations-policy-map-etl'
nextSequenceToken = None
LogStream = None
LOG_GROUP='AMC-ETL-org-log-group'
LOG_STREAM_NAME = 'ingest-org-data-source-task'
eventMessageList = []

SQS_QUEUE_NAME = "data-source-file-uploaded-queue.fifo"
SQS_QUEUE_URL = f"https://sqs.us-east-1.amazonaws.com/350524609701/{SQS_QUEUE_NAME}"
INITIAL_MESSAGE_WAIT_SECONDS = 20
SUBSEQUENT_MESSAGE_WAIT_SECONDS = 5

MessageWaitSeconds = INITIAL_MESSAGE_WAIT_SECONDS

MODULE_NAME = "ingest-org-data-source-task"

if __name__ == "__main__":
   main()






  except Exception as e:
    logEvent(f'Exception:  {e}')
    trace = traceback.format_exception(None, e, e.__traceback__)
    logEvent(f"{trace}")

  finally:
    logSendEvents()    



```








