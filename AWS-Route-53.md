# Creating domain with AWS Route 53

## 1. Register a domain
### 1.1. Route 53 > Domains > Registered domains > Click `Register Domain` button
![image](https://user-images.githubusercontent.com/10592694/64955124-5bfbe280-d8c2-11e9-88b8-2a89caea40e3.png)

### 1.2. Check and select available domain, click next
![image](https://user-images.githubusercontent.com/10592694/64955306-dc224800-d8c2-11e9-91f3-28fa2c8e51d7.png)

### 1.3. Fill out your informations, click next
![image](https://user-images.githubusercontent.com/10592694/64955381-0e33aa00-d8c3-11e9-898a-f74781a2daf6.png)

### 1.4. After registering, one hosted zone will create automatically.
![image](https://user-images.githubusercontent.com/10592694/64955563-8dc17900-d8c3-11e9-9db5-8a9c3f7142ca.png)

## 2. Request a Certificate with Certificate Manager
### 2.1. Certificate Manager > Click `Request a Certificate` button
![image](https://user-images.githubusercontent.com/10592694/64955635-b77aa000-d8c3-11e9-9bef-f354c8d38157.png)

### 2.2. Click `Request a Certificate` button
![image](https://user-images.githubusercontent.com/10592694/64955716-f7418780-d8c3-11e9-9a48-1378a3296c1b.png)

### 2.3. Type your domain and click `Next` button
![image](https://user-images.githubusercontent.com/10592694/64955771-13452900-d8c4-11e9-8303-cf01f9536553.png)

### 2.4. Click `Review` button
![image](https://user-images.githubusercontent.com/10592694/64955837-2f48ca80-d8c4-11e9-9ec4-c91a19d557f2.png)

### 2.5. Click `Confirm and request` button
![image](https://user-images.githubusercontent.com/10592694/64955873-4687b800-d8c4-11e9-9c99-be06422a62c0.png)

### 2.6. If you created domain through route 53 you can click `Create record in Route 53` button, click it to create record.
![image](https://user-images.githubusercontent.com/10592694/64956175-f3facb80-d8c4-11e9-98f2-d67b3a7346b4.png)
from : https://docs.aws.amazon.com/ko_kr/acm/latest/userguide/gs-acm-validate-dns.html

### 2.7. After few minutes, status will change as `Issued`.
![image](https://user-images.githubusercontent.com/10592694/64956260-2b697800-d8c5-11e9-9079-1ed06bcbbf09.png)

## 3. Combine your certificate with your nlb(Network Load Balancer)
### 3.1. EC2 > LOAD BALANCING > LoadBalancers > Your LoadBalancer > Listeners tab > Click `Add listener` button
![image](https://user-images.githubusercontent.com/10592694/64956582-f27dd300-d8c5-11e9-8657-176a010f2e1f.png)

### 3.2. Select TLS for Protocol:port, it forwards to your eb target group, select recent TLS for security policy, and select ACM which you created for SSL certificate
![image](https://user-images.githubusercontent.com/10592694/64956710-3375e780-d8c6-11e9-9423-87857944362b.png)

### 3.3. Just leave 443 port listener
![image](https://user-images.githubusercontent.com/10592694/64956977-c7e04a00-d8c6-11e9-82a7-2279883b107d.png)

## 4. Connect your domain with nlb
### 4.1. Route 53 > Hosted zones > Click your hosted zone
![image](https://user-images.githubusercontent.com/10592694/64957115-20afe280-d8c7-11e9-817c-c4ac6186e345.png)


### 4.2. Click `Create record set` button
![image](https://user-images.githubusercontent.com/10592694/64957206-640a5100-d8c7-11e9-939f-bb402836ef05.png)

### 4.3. Type url, select A - IPv4 address for type, click Yes for Alis, type your nlb name, and click `Create` button.
![image](https://user-images.githubusercontent.com/10592694/64957292-94ea8600-d8c7-11e9-846a-7f9a4b90ba68.png)

### 4.4. Now url which you typed is connected with your nlb
