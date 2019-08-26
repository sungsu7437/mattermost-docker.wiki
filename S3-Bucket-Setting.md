# Creating AWS S3, IAM User for Mattermost file storage system

https://docs.aws.amazon.com/ko_kr/AmazonS3/latest/dev/example-walkthroughs-managing-access-example1.html

## 1. Create Resources (a Bucket and an IAM User) in Account A and Grant Permissions
### 1.1. Create Resources (a bucket and an IAM user)
#### a. In the Amazon S3 console create bucket for file storage system.
<img src="https://user-images.githubusercontent.com/10592694/63423765-f6920e80-c447-11e9-94da-076b1e1985dc.png" width="50%">

#### b. In the IAM console, create a user and download the credentials.
<img src="https://user-images.githubusercontent.com/10592694/63423342-0e1cc780-c447-11e9-88c9-30a7d100f233.png" width="50%">

### 1.2. Grant Permissions.
#### a. In the Amazon S3 console, attach the following bucket policy to the bucket (files storage).
```
{
   "Version": "2012-10-17",
   "Statement": [
      {
         "Sid": "statement1",
         "Effect": "Allow",
         "Principal": {
            "AWS": "arn:aws:iam::AccountA-ID:user/Your_User_Name"
         },
         "Action": [
            "s3:GetBucketLocation",
            "s3:ListBucket"
         ],
         "Resource": [
            "arn:aws:s3:::Your_Bucket_name"
         ]
      },
      {
         "Sid": "statement2",
         "Effect": "Allow",
         "Principal": {
            "AWS": "arn:aws:iam::AccountA-ID:user/Your_User_Name"
         },
         "Action": [
             "s3:GetObject"
         ],
         "Resource": [
            "arn:aws:s3:::Your_Bucket_name/*"
         ]
      }
   ]
}
```
<img src="https://user-images.githubusercontent.com/10592694/63424380-41f8ec80-c449-11e9-9839-5f6569697aae.png" width="80%">

#### b. Create an inline policy for the user by using the following policy.
```
{
   "Version": "2012-10-17",
   "Statement": [
      {
         "Sid": "PermissionForObjectOperations",
         "Effect": "Allow",
         "Action": [
            "s3:PutObject"
         ],
         "Resource": [
            "arn:aws:s3:::Your_Bucket_name/*"
            "arn:aws:s3:::Your_Bucket_name2/*"
         ]
      }
   ]
}
```
<img src="https://user-images.githubusercontent.com/10592694/63424791-26421600-c44a-11e9-8a8e-998ca506d283.png" width="50%">

## 2. Test Permissions
### 2.1. Update the AWS CLI config file by adding the following User profile with 'aws configure --profile user' command.
https://docs.aws.amazon.com/ko_kr/AmazonS3/latest/dev/policy-eval-walkthrough-download-awscli.html
```
[profile User]
aws_access_key_id = access-key
aws_secret_access_key = secret-access-key
region = us-west-2
```

### 2.2. Verify that Dave can perform the operations as granted in the user policy.
#### a. Verify that Dave can perform the operations as granted in the user policy. The --body parameter in the command identifies the source file to upload. The --key parameter provides the key name for the object.

```
aws s3api put-object --bucket examplebucket --key HappyFace.jpg --body HappyFace.jpg --profile User
```

<img src="https://user-images.githubusercontent.com/10592694/63426602-35c35e00-c44e-11e9-837a-f4a20956674e.png" width="80%">
<img src="https://user-images.githubusercontent.com/10592694/63426660-57244a00-c44e-11e9-98ce-1bd07201d2e4.png" width="80%">

#### b. Execute the following AWS CLI command to get the object.

```
aws s3api get-object --bucket examplebucket --key HappyFace.jpg OutputFile.jpg --profile User
```
