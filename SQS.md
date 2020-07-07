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
