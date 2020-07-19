# Lambda Integration

## What's in Lambda's event when using LAMBDA_PROXY?

Here's a list of keys in `event` (for a request):  
```
resource 
path 
httpMethod 
headers 
multiValueHeaders 
queryStringParameters 
multiValueQueryStringParameters 
pathParameters 
stageVariables 
requestContext 
body 
isBase64Encoded
```