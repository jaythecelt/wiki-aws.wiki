# Boto3 Client receive_message(...)
Docs: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/sqs.html#SQS.Client.receive_message

## Example return when message is present:
```
{
  "Messages": [
    {
      "MessageId": "9666f5f7-0330-4044-b87c-7438d0d8305c",
      "ReceiptHandle": "AQEBcaCBZ1T5XHUl/RdAv......JA=",
      "MD5OfBody": "cb8457997b049b14df5a641135e7d0d0",
      "Body": "{\"version\":\"0\",\"id\":\"ce8ad0f6-a952-e51a-332b-08b90db5219d\",........\"eventCategory\":\"Data\"}}"
    }
  ],
  "ResponseMetadata": {
    "RequestId": "748e0b87-7b34-590c-9158-5cf9df3a76ac",
    "HTTPStatusCode": 200,
    "HTTPHeaders": {
      "x-amzn-requestid": "748e0b87-7b34-590c-9158-5cf9df3a76ac",
      "date": "Tue, 07 Jul 2020 16:24:53 GMT",
      "content-type": "text/xml",
      "content-length": "3664"
    },
    "RetryAttempts": 0
  }
}
```
### Body from above message is a string that has to be converted to JSON or python dictionary
```
{
  "version": "0",
  "id": "ce8ad0f6-a952-e51a-332b-08b90db5219d",
  "detail-type": "AWS API Call via CloudTrail",
  "source": "aws.s3",
  "account": "350524609701",
  "time": "2020-07-07T16:24:28Z",
  "region": "us-east-1",
  "resources": [],
  "detail": {
    "eventVersion": "1.07",
    "userIdentity": {
      "type": "IAMUser",
      "principalId": "AIDAVDHHFCSS6QJOOJKBC",
      "arn": "arn:aws:iam::350524609701:user/jaydev",
      "accountId": "350524609701",
      "accessKeyId": "ASIAVDHHFCSSWUOHDS72",
      "userName": "jaydev",
      "sessionContext": {
        "attributes": {
          "creationDate": "2020-07-07T15:45:39Z",
          "mfaAuthenticated": "false"
        }
      }
    },
    "eventTime": "2020-07-07T16:24:28Z",
    "eventSource": "s3.amazonaws.com",
    "eventName": "PutObject",
    "awsRegion": "us-east-1",
    "sourceIPAddress": "107.77.226.41",
    "userAgent": "[Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.116 Safari/537.36]",
    "requestParameters": {
      "X-Amz-Date": "20200707T162427Z",
      "bucketName": "heudia.org.etl",
      "X-Amz-Algorithm": "AWS4-HMAC-SHA256",
      "x-amz-acl": "private",
      "X-Amz-SignedHeaders": "content-md5;content-type;host;x-amz-acl;x-amz-storage-class",
      "Host": "s3.us-east-1.amazonaws.com",
      "X-Amz-Expires": "300",
      "key": "organization-json-example.json",
      "x-amz-storage-class": "STANDARD"
    },
    "responseElements": null,
    "additionalEventData": {
      "SignatureVersion": "SigV4",
      "CipherSuite": "ECDHE-RSA-AES128-GCM-SHA256",
      "bytesTransferredIn": 48690,
      "AuthenticationMethod": "QueryString",
      "x-amz-id-2": "Vs7JeJ7cEwUNCU+LTRlgbGsHxPZYjmVFdERkvERd5BUHTxH6URwn6c6WnClxOQ7k2yXlo2/Kimk=",
      "bytesTransferredOut": 0
    },
    "requestID": "D090A097083835C9",
    "eventID": "23b14b38-62de-4c6a-90a4-c4b273d9b51b",
    "readOnly": false,
    "resources": [
      {
        "type": "AWS::S3::Object",
        "ARN": "arn:aws:s3:::heudia.org.etl/organization-json-example.json"
      },
      {
        "accountId": "350524609701",
        "type": "AWS::S3::Bucket",
        "ARN": "arn:aws:s3:::heudia.org.etl"
      }
    ],
    "eventType": "AwsApiCall",
    "managementEvent": false,
    "recipientAccountId": "350524609701",
    "eventCategory": "Data"
  }
}
```

## Example return when queue is empty (no 'Messages' JSON array object):
```
{
  "ResponseMetadata": {
    "RequestId": "86dea06e-0481-5b5f-867c-f7109bea58ba",
    "HTTPStatusCode": 200,
    "HTTPHeaders": {
      "x-amzn-requestid": "86dea06e-0481-5b5f-867c-f7109bea58ba",
      "date": "Tue, 07 Jul 2020 16:05:19 GMT",
      "content-type": "text/xml",
      "content-length": "240"
    },
    "RetryAttempts": 0
  }
}
```


# Queue Test

import boto3
from boto3.dynamodb.conditions import Key, Attr
import simplejson
import time
import os

nextSequenceToken = None
LogClient = None
LogStream = None
LOG_GROUP='AMC-ETL-org-log-group'
LOG_STREAM_NAME = 'test'

SQS_QUEUE_NAME = "fargate-test-queue.fifo"
SQS_QUEUE_URL = f"https://sqs.us-east-1.amazonaws.com/350524609701/{SQS_QUEUE_NAME}"
INITIAL_MESSAGE_WAIT_SECONDS = 20
SUBSEQUENT_MESSAGE_WAIT_SECONDS = 5

MessageWaitSeconds = INITIAL_MESSAGE_WAIT_SECONDS
SQSclient =None

eventMessageList = []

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
  global LogClient

  if LogClient is None:
    LogClient=session.client(
        'logs',
        region_name = 'us-east-1'
    )

  if LogStream is None:
    LogStream = f'{round(time.time()*1000)} {LOG_STREAM_NAME}'
    LogClient.create_log_stream(logGroupName=LOG_GROUP, logStreamName=LogStream)
    nextSequenceToken = '0'

  response = LogClient.put_log_events(
      logGroupName=LOG_GROUP,
      logStreamName=LogStream,
      sequenceToken= nextSequenceToken,
      logEvents=eventMessageList
    )

  nextSequenceToken = response['nextSequenceToken']



class CsvFile:
  def __init__(self, fullPath, bucket, filename):
    self.fullPath = fullPath
    self.bucket = bucket
    self.filename = filename



def getCsvFileFromQueue():
  global MessageWaitSeconds
  global SQSclient

  if SQSclient is None:
    SQSclient = session.client('sqs', region_name='us-east-1')

  # ------------------------------------------- #
  # Get a message from the queue                #
  # ------------------------------------------- #
  resp = SQSclient.receive_message(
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
  except:
    logEvent(f"ERROR: Could not parse message Body: {bodyStr}")
    csvFile = None
  # -------------------------------------------- #
  # Delete the SQS Message                       #
  # -------------------------------------------- #
  try:
    resp = SQSclient.delete_message(
        QueueUrl=SQS_QUEUE_URL,
        ReceiptHandle=msgHandle
    )
  except SQS.Client.exceptions.InvalidIdFormat:
    logEvent(f"ERROR: InvalidIdFormat exception when deleting message from queue {SQS_QUEUE_URL}. MessageId:{msgId} ReceiptHandle: {ReceiptHandle}")
  except SQS.Client.exceptions.ReceiptHandleIsInvalid:
    logEvent(f"ERROR: ReceiptHandleIsInvalid exception when deleting message from queue {SQS_QUEUE_URL}. MessageId:{msgId} ReceiptHandle: {ReceiptHandle}")
  finally:
    return csvFile
                


def main():
  logEvent("Start Test")
  csvFile = getCsvFileFromQueue()
  # Typically expect only one message, but process multiples just in case
  while csvFile is not None:
    # Do the thing #
    logEvent(f"Found csvFile: {csvFile.fullPath}  {csvFile.bucket}  {csvFile.filename}")
    csvFile = getCsvFileFromQueue()

  logEvent("Fargate Test Done.")
  logSendEvents()

if __name__ == "__main__":
   main()

