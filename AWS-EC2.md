# 

## 0. Setting config.json file
### 0.1. Download mattermost
```
mkdir /mattermost
cd /mattermost
wget https://releases.mattermost.com/5.14.2/mattermost-5.14.2-linux-amd64.tar.gz
tar xvf mattermost-5.14.2-linux-amd64.tar.gz
rm -f mattermost-5.14.2-linux-amd64.tar.gz
```

### 0.2. Export parameters (S3_ACCESS_KEY_ID should be the user you [created](https://github.com/sungsu7437/mattermost-docker/wiki/AWS-S3-Bucket))
```
export DB_HOST=mattermost-exmaple.rds.amazonaws.com
export DB_PORT=5432
export MM_DBNAME=YOUR_DBNAME
export MM_USERNAME=YOUR_USERNAME
export MM_PASSWORD=YOUR_PASSWORD
export MM_PLUGIN_ENABLE_UPLOADS=true

export MM_DRIVER_NAME=amazons3
export MM_AMAZON_S3_BUCKET=YOUR_BUCKET
export MM_AMAZON_S3_ACCESS_KEY_ID=YOUR_ACCESS_KEY
export MM_AMAZON_S3_REGION=us-west-2
export MM_AMAZON_S3_SECRET_ACCESS_KEY=YOUR_SECRET_ACCESS_KEY
```

### 0.3. Create following shell script file
```
#!/bin/sh
# Function to generate a random salt
generate_salt() {
  tr -dc 'a-zA-Z0-9' < /dev/urandom | fold -w 48 | head -n 1
}

# Read environment variables or set default values
DB_HOST=${DB_HOST:-db}
DB_PORT_NUMBER=${DB_PORT_NUMBER:-5432}
MM_DBNAME=${MM_DBNAME:-mattermost}
MM_CONFIG=${MM_CONFIG:-/mattermost/mattermost/config/config.json}

# Read environment variables for Amazon S3 file storage
MM_DRIVER_NAME=${MM_DRIVER_NAME:-local}
MM_AMAZON_S3_BUCKET=${MM_AMAZON_S3_BUCKET:-""}
MM_AMAZON_S3_REGION=${MM_AMAZON_S3_REGION:-""}
MM_AMAZON_S3_ACCESS_KEY_ID=${MM_AMAZON_S3_ACCESS_KEY_ID:-""}
MM_AMAZON_S3_SECRET_ACCESS_KEY=${MM_AMAZON_S3_SECRET_ACCESS_KEY:-""}

MM_PLUGIN_ENABLE_UPLOADS=${MM_PLUGIN_ENABLE_UPLOADS:-false}

ENCODED_PASSWORD=$(printf %s $MM_PASSWORD | jq -s -R -r @uri)
MM_SQLSETTINGS_DATASOURCE="postgres://$MM_USERNAME:$ENCODED_PASSWORD@$DB_HOST:$DB_PORT_NUMBER/$MM_DBNAME?sslmode=disable&connect_timeout=10"

# Substitue some parameters with jq
jq '.LogSettings.EnableConsole = true' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.LogSettings.ConsoleLevel = "ERROR"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.FileSettings.Directory = "/mattermost/data/"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.FileSettings.EnablePublicLink = true' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.FileSettings.PublicLinkSalt = "'$(generate_salt)'"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.EmailSettings.SendEmailNotifications = false' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.EmailSettings.FeedbackEmail = ""' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.EmailSettings.SMTPServer = ""' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.EmailSettings.SMTPPort = ""' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.EmailSettings.InviteSalt = "'$(generate_salt)'"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.EmailSettings.PasswordResetSalt = "'$(generate_salt)'"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.RateLimitSettings.Enable = true' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.SqlSettings.DriverName = "postgres"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.SqlSettings.AtRestEncryptKey = "'$(generate_salt)'"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.SqlSettings.DataSource = "'${MM_SQLSETTINGS_DATASOURCE}'"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.PluginSettings.Directory = "/mattermost/plugins/"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
# Substitue filesystem parameters with jq
jq '.FileSettings.DriverName = "'${MM_DRIVER_NAME}'"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.FileSettings.AmazonS3Bucket = "'${MM_AMAZON_S3_BUCKET}'"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.FileSettings.AmazonS3Region = "'${MM_AMAZON_S3_REGION}'"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.FileSettings.AmazonS3AccessKeyId = "'${MM_AMAZON_S3_ACCESS_KEY_ID}'"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.FileSettings.AmazonS3SecretAccessKey = "'${MM_AMAZON_S3_SECRET_ACCESS_KEY}'"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
jq '.PluginSettings.EnableUploads = "'${MM_PLUGIN_ENABLE_UPLOADS}'"' $MM_CONFIG > $MM_CONFIG.tmp && mv $MM_CONFIG.tmp $MM_CONFIG
```

**Needs jq and awscli**
```
apt install jq -y
apt install python3-pip -y
apt install -y awscli 
pip3 install awscli --upgrade --user
```


### 0.3. Run shell script and upload config.json to S3
```
./run.sh
aws s3 cp /mattermost/mattermost/config/config.json s3://your_bucket/config.json
```

## 1.EC2 instance

### 1.1. Create IAM Role for EC2 to access S3 and attach IAM role when you creating the instance
![image](https://user-images.githubusercontent.com/10592694/74502960-b57c4200-4f32-11ea-844a-9402ba31234b.png)

### 1.2. Create instance with following userdata
```
#!/bin/bash
apt update -y
apt install jq -y
apt install python3-pip -y
apt install -y awscli 
pip3 install awscli --upgrade --user
mkdir /mattermost
cd /mattermost
wget https://releases.mattermost.com/5.14.2/mattermost-5.14.2-linux-amd64.tar.gz
tar xvf mattermost-5.14.2-linux-amd64.tar.gz
rm -f mattermost-5.14.2-linux-amd64.tar.gz
mkdir /mattermost/mattermost/data
chmod 755 /mattermost/mattermost -R

export PATH="/mattermost/mattermost/bin:${PATH}"
cd /mattermost/mattermost
rm /mattermost/mattermost/config/config.json
aws s3 cp s3://your_bucket/config.json /mattermost/mattermost/config/config.json
mattermost
```

