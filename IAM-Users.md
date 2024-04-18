# IAM Users

## Creation

* Open AWS IAM Dashboard

* Go to the Users menu and click "Create User"

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/d68bf884-a9dc-444e-98c8-ae34adefdfca)

* Name the user and leave grant aws console access unchecked

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/84493f67-291b-4725-a904-4d301fa9c153)

* Click continue and then select attack policies directly

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/cd24f388-03c3-4c96-8933-ef8afc5c447f)

* Select the permissions you want to grant, for the case of this project we want as few permissions as possible so we only grant S3 access

* Then click next and create user

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/2663ada8-fec5-44d9-b81e-78b65ac91c4a)

* From here you need to get an access key for the IAM user, so go back to the users menu and click on the user you just created

* Then you should see the option to create an access key, create the key and keep it safe this is how you are going to access the user through you password manager

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/94ae6018-66b3-4a4d-be6f-b69845c8bb0a)

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/4c3ebfaf-665e-451a-86c7-d7e7f8ff39cf)

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/7cf1626b-6fa9-4862-bda3-0bb6fe9b5fc5)


```python
# Initialize Boto3 client for Amazon S3 IAM User
s3 = boto3.client(
    's3',
    aws_access_key_id='Access Key', # If you are Testing this contact Max and I will give you a temp one
    aws_secret_access_key='Secret Access Key',
)
```