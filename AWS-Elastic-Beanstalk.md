#  AWS Elasticbeanstalk service for mattermost

## 1. Configuring Dockerrun.aws.json
### 1.1. Setting `environment` values of Dockerrun.aws.json
```
{
    "AWSEBDockerrunVersion": "2",
    "volumes": [
        {
            "name": "etclocaltime",
            "host": {
                "sourcePath": "/etc/localtime"
            }
        }
    ],
    "containerDefinitions": [
        {
            "name": "app",
            "image": "sungsu7437/mattermost-prod-app:latest",
            "memory": 1024,
            "essential": true,
            "mountPoints": [
                {
                    "sourceVolume": "etclocaltime",
                    "containerPath": "/etc/localtime"
                }
            ],
            "environment": [
              {
                "name": "DB_HOST",
                "value": "db_endpoint"
              }, {
                "name": "DB_PORT",
                "value": "5432"
              }, {
                "name": "MM_USERNAME",
                "value": "postgres"
              }, {
                "name": "MM_PASSWORD",
                "value": "db_password"
              }, {
                "name": "MM_DBNAME",
                "value": "mattermost"
              }, {
                "name": "MM_DRIVER_NAME",
                "value": "amazons3"
              }, {
                "name": "MM_AMAZON_S3_BUCKET",
                "value": "BUCKET_NAME"
              }, {
                "name": "MM_AMAZON_S3_REGION",
                "value": "us-west-2"
              }, {
                "name": "MM_AMAZON_S3_ACCESS_KEY_ID",
                "value": "XXXX"
              }, {
                "name": "MM_AMAZON_S3_SECRET_ACCESS_KEY",
                "value": "XXXX"
              }
            ],
            "portMappings": [
                {
                    "hostPort": 80,
                    "containerPort": 8000
                }
            ]
        }
    ]
}
```
### 1.2. Setting EC2 instance as `private`
https://docs.aws.amazon.com/ko_kr/elasticbeanstalk/latest/dg/using-features.managing.vpc.html
```
mkdir .ebextensions
vi .ebextensions/vpc.config

option_settings:
   aws:ec2:vpc:
      VPCId: vpc-087a68c03b9c50c84
      AssociatePublicIpAddress: 'false'
      ELBScheme: public
      ELBSubnets: subnet-0fe6b36bcb0ffc462,subnet-032fe3068297ac5b2
      Subnets: subnet-026c6117b178a9c45,subnet-0839e902f656e8bd1

```
* `DB_HOST` : AWS RDS postgreSQL DB Endpoint
* `MM_USERNAME` : AWS RDS postgreSQL DB Username
* `MM_PASSWORD` : AWS RDS postgreSQL DB Password

* `MM_DRIVER_NAME` : amazons3
* `MM_AMAZON_S3_BUCKET` : AWS S3 bucket name
* `MM_AMAZON_S3_REGION` : AWS S3 bucket region

* `MM_AMAZON_S3_ACCESS_KEY_ID` : AWS access key id
* `MM_AMAZON_S3_SECRET_ACCESS_KEY` : AWS secret access key

## 2. Install
### 2.1. Needs EB Cli
https://docs.aws.amazon.com/ko_kr/elasticbeanstalk/latest/dg/eb-cli3.html

### 2.2. Run following commands to run AWS Elasticbeanstalk service


```
eb init
eb create prod -i t2.small --elb-type network
```
<img src="https://user-images.githubusercontent.com/10592694/63669989-763c2680-c816-11e9-9c15-a3ce9ba3e4f1.png" width="70%">

![image](https://user-images.githubusercontent.com/10592694/63670200-04181180-c817-11e9-8d64-27136ce2284f.png)


## 3. Check Mattermost
### 3.1. After few minutes, check the URL in AWS Elasticbeanstalk page
![image](https://user-images.githubusercontent.com/10592694/63670478-c23b9b00-c817-11e9-8c71-93f64c0947fc.png)

![image](https://user-images.githubusercontent.com/10592694/63670568-0c248100-c818-11e9-8312-bdacb3064413.png)

## 4. Update Dockerrun.aws.json 
### 4.1. After you fix the Dockerrun.aws.json file, run following command to update your container
```
eb deploy
```
![image](https://user-images.githubusercontent.com/10592694/63742005-59fdbf80-c8d2-11e9-8083-ec61efecd17b.png)
