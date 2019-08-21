https://docs.aws.amazon.com/ko_kr/AmazonECS/latest/developerguide/ecs-cli-tutorial-fargate.html

## 1. Create the Task Execution IAM Role
### 1.1. Create a file named task-execution-assume-role.json with the following contents:
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "",
      "Effect": "Allow",
      "Principal": {
        "Service": "ecs-tasks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```
### 1.2. Create the task execution role:
```
aws iam --region us-west-2 create-role --role-name ecsTaskExecutionRole --assume-role-policy-document file://task-execution-assume-role.json
```

### 1.3. Attach the task execution role policy:
```
aws iam --region us-west-2 attach-role-policy --role-name ecsTaskExecutionRole --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
```

## 2. Installing the Amazon ECS CLI
https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_CLI_installation.html

### 2.1. Download the Amazon ECS CLI
```
sudo curl -o /usr/local/bin/ecs-cli https://amazon-ecs-cli.s3.amazonaws.com/ecs-cli-linux-amd64-latest
```

### 2.2. Apply Execute Permissions to the Binary
```
sudo chmod +x /usr/local/bin/ecs-cli
```

## 3. Configure the Amazon ECS CLI

### 3.1. Create a cluster configuration 
```
ecs-cli configure --cluster tutorial --default-launch-type FARGATE --config-name tutorial --region us-west-2
```

### 3.2. Create a CLI profile using your access key and secret key
```
ecs-cli configure profile --access-key **AWS_ACCESS_KEY_ID** --secret-key **AWS_SECRET_ACCESS_KEY** --profile-name tutorial-profile
```

## 4. Create a Cluster and Configure the Security Group

### 4.1. Create an Amazon ECS cluster with the **ecs-cli** up command
```
ecs-cli up --cluster-config tutorial --ecs-profile tutorial-profile
```
![image](https://user-images.githubusercontent.com/10592694/63404198-398abc80-c41d-11e9-926c-7b4ba207e4e2.png)

### 4.2. Using the AWS CLI, retrieve the default security group ID for the VPC. Use the VPC ID from the previous output:
```
aws ec2 describe-security-groups --filters Name=vpc-id,Values=VPC_ID --region us-west-2
```

### 4.3. Using AWS CLI, add a security group rule to allow inbound access on port 80
aws ec2 authorize-security-group-ingress --group-id **security_group_id** --protocol tcp --port 80 --cidr 0.0.0.0/0 --region us-west-2