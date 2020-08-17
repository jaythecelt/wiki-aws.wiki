# References
- https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3-commands.html

- https://dev.to/matthewvielkind/getting-started-with-aws-lambda-layers-4ipk

To build and install Pandas:
- https://hackersandslackers.com/pandas-with-aws-lambda

>  
>Suggest using an EC2 development server  (see page on how to configure)  
>  

# Install Package(s) and Create Zip File
1. `mkdir ~/llayers` if there isn't one already.  This is just a conveinent place for the layers.
1. `cd llayers`
1. `mkdir -p <pkg-name>-layer/python`
1. Install the package into the new dir: `pip3 install <pkg-name> -t <pkg-name>-layer/python`
1. Zip it!
  - `cd <pkg-name>-layer`
  - `zip -r aws-<pkg-name>-layer.zip python`
1. Upload file to S3 via aws cli: `aws s3 cp aws-<pkg-name>-layer.zip s3://heudia-amc-dev.s3.amazonaws.com/lambda/layers/`  








# Build and install pandas
> https://hackersandslackers.com/pandas-with-aws-lambda
  
  
1. Spinup a dev server and ssh in (see ______)
1. Create virtualenv:  
   `virtualenv pandasenv` 
1. Activate:
   `source pandasenv/bin/activate`
1. We're building an environment with the lambda function to upload to AWS Lambda.  We'll also use a Lambda layer for numpy.
1. `rm __pycache__` 
1. Download **AMI compatible version of pandas** from https://pypi.org/project/pandas/#files.  **Must use the '*-manylinux1-x86_64.whl' version.**
   'wget https://files.pythonhosted.org/packages/8e/86/c14387d6813ebadb7bf61b9ad270ffff111c8b587e4d266e07de774e385e/pandas-1.0.4-cp36-cp36m-manylinux1_x86_64.whl'
1. Unzip the file in the same dir as the lamba_function.py:  
   `unzip pandas-1.0.4-cp36-cp36m-manylinux1_x86_64.whl`
1. install s3fs: `pip install s3fs`
1. Remove whl files, *.dist-info, and __pycache__. 
   `rm -r *.whl *.dist-info __pycache__`
1. Prepare new archive: `zip -r organization_etl_lambda_env.zip .`
1. `deactivate`
1. Upload file to S3 via aws cli:  
  `aws s3 cp organization_etl_lambda_env.zip  s3://heudia-amc-dev/lambda/`  



# Add a predefined layer to AWS Lambda
1. Select the function in the console
1. Click on the 'Layers' box
1. Under 'Layers', click the 'Add a layer' button
1. "Select from a list ..."
1. Select the layer name and version in the dropdowns
1. 'Add'

# Add a Custom Layer to AWS Lambda
1. Upload file to S3 via aws cli:  
  `aws s3 cp <zip-file-name>.zip  s3://<bucket>`  ex: `s3://heudia-amc-dev/lambda/`
1. In the console, go to Lambda->Layers
1. Create layer button
1. Add name, upload source
1. Add the S3 url: `https://heudia-amc-dev.s3.amazonaws.com/lambda/python-Pandas1-0-4.zip`
1. Add compatible runtimes
1. Click `Create`  
1. Copy the arn ex:`arn:aws:lambda:us-east-1:350524609701:layer:python-pandas-s3fs-layer:1`
1. Back to the function and click on the layers icon, then 'Add a layer'
1. Select from the dropdowns, or add the arn.  Click "Add"

## Example code that tests for numpy and pandas
```
import numpy as np
import pandas as pd

def handler(event, context):
    dates = pd.date_range('20181201', periods=6)
    df = pd.DataFrame(np.random.randn(6, 4), index=dates, columns=list('ABCD'))
    print(df)
```



