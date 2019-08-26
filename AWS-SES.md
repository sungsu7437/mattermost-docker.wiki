# Using Amazon SES SMTP Interface for Mattermost Emailing service
https://forum.mattermost.org/t/disabling-user-email-notifications-by-default/3901

We want SMTP for just password reset system, but they combined email notifications and password reset for systems.

If users don't set `Account Settings > Notifications > Email notifications` as `Never`, then email will sending events happen too much times.

**So it just wastes your money**, don't use this service or you have to set all user's config setting `Account Settings > Notifications > Email notifications` as `Never`.

<img src="https://user-images.githubusercontent.com/10592694/63701357-c55a7980-c85f-11e9-975d-24a8e5d8bb40.png" width="40%">
<br>

<img src="https://user-images.githubusercontent.com/10592694/63702360-cb515a00-c861-11e9-8da2-9f0e7c804c38.png" width="70%">

## 1. Create SMTP Credentials
### 1.1. AWS SES Console > SMTP Settings > Create My SMTP Credentials
![image](https://user-images.githubusercontent.com/10592694/63701845-baecaf80-c860-11e9-87a9-2cd465a09135.png)
### 1.2. Create SMTP Credentials and download it.
![image](https://user-images.githubusercontent.com/10592694/63701964-fb4c2d80-c860-11e9-8033-9c6c298ac021.png)

### 1.3. Remember SMTP Username and SMTP Password
![image](https://user-images.githubusercontent.com/10592694/63702187-6eee3a80-c861-11e9-8263-fbe61d2b95c5.png)

### 1.4. Email Addresses > Verify a New Email Address 
#### Verify the email to send email
![image](https://user-images.githubusercontent.com/10592694/63703416-eb821880-c863-11e9-9cdb-3bc56c075b66.png)

## 2. Configure SMTP settings
### 2.1. Click System Console menu
<img src="https://user-images.githubusercontent.com/10592694/63702264-96dd9e00-c861-11e9-905b-4d306830c7b7.png" width="40%">

### 2.2. Environment > Web Server 
#### Set Site URL value as `your URL`, Listen Address as `:80`
![image](https://user-images.githubusercontent.com/10592694/63703076-33547000-c863-11e9-9f20-5614629edd98.png)


### 2.3. SITE CONFIGURATION > Notifications
#### Click Enable Email Notifications as true.

![image](https://user-images.githubusercontent.com/10592694/63702638-461a7500-c862-11e9-8203-cb86bca651ef.png)

#### Set Notification From Address, Notification Reply-To Address variables as verified email.

![image](https://user-images.githubusercontent.com/10592694/63703885-d8237d00-c864-11e9-958a-4e73fc5dc040.png)

### 2.4. Environment > SMTP
#### Set SMTP Server, SMTP Port, SMTP Server Username, SMTP Server Password values from AWS SES Service which you created.
![image](https://user-images.githubusercontent.com/10592694/63704320-c8586880-c865-11e9-9233-17e9197580c5.png)

#### Select TLS as Connection Security and click `test connection` to check it works well.
![image](https://user-images.githubusercontent.com/10592694/63704620-5fbdbb80-c866-11e9-9d2d-c8be9044e468.png)

## 3. Checking Email Service
### Go to login page and click `I forgot my password` button
<img src="https://user-images.githubusercontent.com/10592694/63704831-d65ab900-c866-11e9-9902-396b7dc9a4e2.png" width="70%">

### Type your email
<img src="https://user-images.githubusercontent.com/10592694/63704894-0013e000-c867-11e9-94ac-56d33197aa90.png" width="70%">
<img src="https://user-images.githubusercontent.com/10592694/63704989-2b96ca80-c867-11e9-8d14-76846d3c3534.png" width="70%">

### Check the Email
<img src="https://user-images.githubusercontent.com/10592694/63705055-541ec480-c867-11e9-8acc-82d8716dbabb.png" width="70%">

### Change your password
<img src="https://user-images.githubusercontent.com/10592694/63705098-6ef13900-c867-11e9-8fc9-000131b367b9.png" width="70%">

