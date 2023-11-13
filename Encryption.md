# Amazon S3 Planning and instructions

## Pricing

- Free (for now)

## Setup Instructions

### 1\. Create an Amazon S3 Bucket:

-   Log in to the [Amazon S3 Console](https://s3.console.aws.amazon.com/).
-   Click on "Create bucket."
-   Set bucket name, select a region, and configure other settings as needed.
-   Click through the wizard to create the bucket.

### 2\. Configure Bucket Permissions:

-   In the S3 Console, select your bucket.
-   Go to the "Permissions" tab.
-   Set up the necessary permissions. Grant read and write permissions to your application. this is done through a bucket policy or by configuring access control lists.

### 3\. Access Keys for Your Application:

-   Create an IAM (Identity and Access Management) user in the AWS Console.
-   Attach a policy to the user that grants the necessary permissions for accessing the S3 bucket.
-   Note the access key ID and secret access key for the IAM user.

### 4\. Modify Your Password Manager Code:

-   Update your password manager code to use the AWS SDK for Python (Boto3). Install it if you haven't already: `pip install boto3`.
-   Use the SDK to interact with your S3 bucket. For example, you'll use it to upload and download your encrypted password file.
-   Replace the local file operations in your code with the corresponding S3 operations.












