### 1\. Create an Amazon S3 Bucket:

-   Log in to the [Amazon S3 Console](https://s3.console.aws.amazon.com/).
-   Click on "Create bucket."
-   Set bucket name, select a region, and configure other settings as needed.
-   Click through the wizard to create the bucket.

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/86685c92-52f0-4f8c-b1c7-f52ec741ecc4)


### 2\. Configure Bucket Permissions:

-   In the S3 Console, select your bucket.
-   Go to the "Permissions" tab.
-   Set up the necessary permissions. Grant read and write permissions to your application. this is done through a bucket policy or by configuring access control lists.

### 3\. Access Keys for Your Application:

-   Create an IAM (Identity and Access Management) user in the AWS Console.
-   Attach a policy to the user that grants the necessary permissions for accessing the S3 bucket.
-   Note the access key ID and secret access key for the IAM user.


![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/286ed943-56e4-4a12-ba3e-08f7da3bc90e)








