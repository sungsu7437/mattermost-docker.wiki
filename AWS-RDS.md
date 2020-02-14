# Creating a DB Instance for Database Engine

https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/UserGuide/USER_CreatePostgreSQLInstance.html
## 0. Create Private Subnet Group
### 0.1. Amazon RDB -> Subnet groups -> Create DB Subnet Group
![image](https://user-images.githubusercontent.com/10592694/74400570-a37e9e80-4e61-11ea-8f74-b1ea060ef88d.png)

### 0.2. Select VPC and choose private subnets
![image](https://user-images.githubusercontent.com/10592694/74400726-33bce380-4e62-11ea-97a6-0c48997b7460.png)

## 1. Create a PostgreSQL DB instance
### 1.1. In RDS > Create database page, choose Standard Create and PostgreSQL (10.6-R1)
![image](https://user-images.githubusercontent.com/10592694/74400798-84344100-4e62-11ea-9278-1dfce6c22d2d.png)


### 1.2. Naming as `mattermost` and check Auto generate a password box

![image](https://user-images.githubusercontent.com/10592694/63659914-fb134a00-c7ee-11e9-8219-b540b3a1da13.png)

### 1.3. Select VPC, select Subnet group you created, and choose No for Publicly accessible

![image](https://user-images.githubusercontent.com/10592694/74401324-420bff00-4e64-11ea-8b9c-697449fd88a9.png)


### 1.4. Click Additional configuration and fill out initial database name as `mattermost`

![image](https://user-images.githubusercontent.com/10592694/63660346-fa7bb300-c7f0-11e9-84a2-ff892f418d2f.png)

### 1.5. Click Create database button.

![image](https://user-images.githubusercontent.com/10592694/63663313-e047d200-c7fc-11e9-96ea-9ad6c32103b8.png)

### 1.6. Click View credential details button to check the password

![image](https://user-images.githubusercontent.com/10592694/63663421-459bc300-c7fd-11e9-9c70-c488a3df37dc.png)

![image](https://user-images.githubusercontent.com/10592694/63664086-16d31c00-c800-11e9-839c-41ffc22d83de.png)

<img src="https://user-images.githubusercontent.com/10592694/63668694-c5805800-c812-11e9-889b-a85b9de1121a.png" width="70%">

Remember `Mater username`, `Master password` and `Endpoint` values for input environments

## 2. PostgreSQL Migration

### 2.1. Generate Ubuntu 16.04 AMI and run following commands to install PostgreSQL 10.6
```
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -sc)-pgdg main" > /etc/apt/sources.list.d/PostgreSQL.list'
sudo apt-get -y update
sudo apt-get install postgresql-10
```

### 2.2. Dump Data
```
pg_dump -h {DB_HOST} -U {DB_USERNAME} -W -F t {DB_NAME} > /path/to/your/file/dump_name.tar

pg_dump -h mattermost.example.us-west-2.rds.amazonaws.com -U postgres -W -F t mattermost > dump_name.tar
```

### 2.3. Transfer the dump.tar through S3
#### 2.3.1 Install awscli
```
sudo apt-get install python3-pip -y
sudo pip3 install awscli --upgrade --user
```

#### 2.3.2 Upload dump on S3
```
aws --version
aws s3 cp dump_name.tar s3://postgre-mig-test/
```

![image](https://user-images.githubusercontent.com/10592694/74414241-5d870200-4e84-11ea-9366-80f746c9b6cf.png)

### 2.3.3 Set it as public
![image](https://user-images.githubusercontent.com/10592694/74496330-b2c32200-4f1d-11ea-8303-bfdf22e5dac5.png)

### 2.4. Restore Data
**You have to connect mattermost first to create tables, after then restore the DB**
```
aws s3 cp s3://postgre-mig-test/dump_name.tar dump_name.tar

pg_restore -h {DB_HOST} -d {DB_NAME} /path/to/your/file/dump_name.tar -W -n public -c -U {DB_USER_NAME}

pg_restore -h mattermost.example.us-west-2.rds.amazonaws.com -d mattermost dump_name.tar -W -n public -c -U postgres
```
