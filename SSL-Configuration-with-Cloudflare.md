# SSL Configuration with Cloudflare

## 1. Create free domain with freenom

https://www.freenom.com

![image](https://www.freenom.com/images.v2/logo.png)

### Search free domain and Get it

##### tk region is blocked on cloudflare. use another region 

<img src="https://user-images.githubusercontent.com/10592694/64421954-d156fe80-d0dd-11e9-86c8-c624001565f2.png" width="70%">

<img src="https://user-images.githubusercontent.com/10592694/64422064-19762100-d0de-11e9-9f4c-96d0cfbb36d5.png" width="70%">

### Add cloudflare's Nameserever on your domain

![image](https://user-images.githubusercontent.com/10592694/64424467-239b1e00-d0e4-11e9-8774-1c9acc509cf0.png)

## 2. Set SSL configure your domain with Cloudflare

www.cloudflare.com
### 2.1. Add your domain

![image](https://user-images.githubusercontent.com/10592694/64423008-6bb84180-d0e0-11e9-9177-2326c23fcb26.png)

### Add record, type : `CNAME`, name : `www`, target : `your elastic.com`

![image](https://user-images.githubusercontent.com/10592694/64425021-9c4eaa00-d0e5-11e9-994c-caa5c687a393.png)

### Add cloudflare IPs and your loadbalancer's IPs (subnet IP) on your security group
cloudflare ip ranges : https://www.cloudflare.com/ips/
![image](https://user-images.githubusercontent.com/10592694/64425206-1848f200-d0e6-11e9-9c69-02a1793f4518.png)

## 3. Check URL

![image](https://user-images.githubusercontent.com/10592694/64425375-82fa2d80-d0e6-11e9-974a-a3fe8a2d535e.png)
