### References
- [Export Data from DynamoDB](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/dp-importexport-ddb-part2.html)
- [Import Data from DynamoDB](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/dp-importexport-ddb-part1.html)


# Table Export/Import
[List Pipelines](https://console.aws.amazon.com/datapipeline/home?region=us-east-1#)

## Table Export:
Pipeline Name: jhdev-populate-pipeline - Exports data from datasource-etl to S3    
  - Runs template "Export DynamoDB Table to S3"  

Pipeline Name: jhdev-populate-etl - Imports data from s3 to jhdevDatasourceETL   
  - Runs template "Import DynamoDB backup Data Table from S3"  


