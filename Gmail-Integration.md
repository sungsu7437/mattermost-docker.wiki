# Integrating Mattermost Gmail with GAS(Google Apps Script) and webhook service
REF: https://www.youtube.com/watch?v=wjHp9_NAEJo

## 1. Creating Mattermost Webhook URL
### 1.1. Select Integrations
<img src="https://user-images.githubusercontent.com/10592694/63747570-6722aa80-c8e2-11e9-9fa4-a05378739be3.png" width="50%">

### 1.2. Click Incoming Webhook 
![image](https://user-images.githubusercontent.com/10592694/63747707-bd8fe900-c8e2-11e9-8f9f-9893c2039b3e.png)

### 1.3. Click Add Incoming Webhook
![image](https://user-images.githubusercontent.com/10592694/63748726-def1d480-c8e4-11e9-9af9-730bebbad9a6.png)

### 1.4. Configure the Webhook, check `Lock to this channel` and click save button
![image](https://user-images.githubusercontent.com/10592694/63837227-05cc0b80-c9b6-11e9-843a-e1d37998cb7b.png)

Remember the Webhook URL
![image](https://user-images.githubusercontent.com/10592694/63749393-4f4d2580-c8e6-11e9-8307-5a9d8e92301c.png)

## 2. Set GAS(Google Apps Script)
### 2.1. https://script.google.com/home/start Click New script button.

<img src="https://user-images.githubusercontent.com/10592694/64415412-2e4bb800-d0d0-11e9-9e55-6990b4953dbe.png" width="50%">

<img src="https://user-images.githubusercontent.com/10592694/63750265-1dd55980-c8e8-11e9-8ae0-23f080b594a0.png" width="50%">



### 2.2. Connect your GCP project with your GAS, Google Sheets
#### Resources > Cloud Platform Project
![image](https://user-images.githubusercontent.com/10592694/63928349-5dd44200-ca8a-11e9-85f9-9ec5f5ac5281.png)

#### Type your GCP project number and click `Set Project` button
![image](https://user-images.githubusercontent.com/10592694/63928725-071b3800-ca8b-11e9-8c09-5fced53842b5.png)

![image](https://user-images.githubusercontent.com/10592694/63928915-709b4680-ca8b-11e9-87de-777fde78f258.png)

#### Click Confirm
![image](https://user-images.githubusercontent.com/10592694/63928982-96c0e680-ca8b-11e9-8615-d977a565ba48.png)

#### Connecting finished
![image](https://user-images.githubusercontent.com/10592694/63929047-b5bf7880-ca8b-11e9-9366-a1f1e69124f1.png)

### 2.2. Resources > Advanced Google Services
<img src="https://user-images.githubusercontent.com/10592694/63912419-d4137d00-ca67-11e9-8176-4a97b9549366.png" width="50%">

### 2.3. Check to enable Gmail API
<img src="https://user-images.githubusercontent.com/10592694/63912724-d6c2a200-ca68-11e9-9f0a-c74ea5658dc8.png" width="50%">


### 2.4. https://console.cloud.google.com/apis/library 
![image](https://user-images.githubusercontent.com/10592694/63912770-f8238e00-ca68-11e9-9f3a-60416e8c92db.png)

#### Search Gmail API
![image](https://user-images.githubusercontent.com/10592694/63912792-02458c80-ca69-11e9-8c01-6f61eecd3edc.png)

#### Enable Gmail API
![image](https://user-images.githubusercontent.com/10592694/63912811-0d98b800-ca69-11e9-9de3-fe483c176d84.png)

### 2.5. Copy and paste following code

```
var webhookUrl = "YOUR WEBHOOKURL";
var topicName = "YOUR TOPIC NAME";
var gmailId = "YOUR GMAIL ID";

function doPost(e) {
  checkInbox()
  return 200;
}

function enrollEmail() {
  var watchRes = Gmail.newWatchRequest();
  watchRes.labelIds = ["INBOX"];
  watchRes.labelFilterAction = "include";
  watchRes.topicName = topicName;
  
  Logger.log(watchRes.topicName)
  
  var response =  Gmail.Users.watch(watchRes, gmailId);
  Logger.log(response)
  
  return response.historyId
}

function stopEmail() {
  var response =  Gmail.Users.stop(gmailId)
  Logger.log(response)
}


function checkInbox() {
  var threads = GmailApp.getInboxThreads(0, 10);
  
  for (var i = 0; i < threads.length; i++) {
    if(!threads[i].isUnread())
      continue;
    
    var messages = [];
    messages = messages.concat(threads[i].getMessages())
    
    for (var j = 0; j < messages.length; j++) {
      var message = messages[j];
      var output = '*New Email*';
      
      output += '\n*from:* ' + message.getFrom();
      output += '\n*to:* ' + message.getTo();
      output += '\n*cc:* ' + message.getCc();
      output += '\n*date:* ' + message.getDate();
      output += '\n*subject:* ' + message.getSubject();
      output += '\n*body:* ' + message.getPlainBody();
      Logger.log(output);
      postMmost(output)
    }
    
    threads[i].markRead();
  }
}

function postMmost(msgBody){
  var payload = {
    "text" : msgBody,
    "icon_url" : "https://www.gstatic.com/images/icons/material/product/1x/gmail_64dp.png",
    "username" : "gmail",
  }

  var options = {
    "method" : "POST",
    "contentType" : "application/json",
    "payload" : JSON.stringify(payload)
  }

  var response = UrlFetchApp.fetch(webhookUrl, options);
  var content = response.getContentText("UTF-8");
}
```

### 2.6. Publish > Deploy as Web App
![image](https://user-images.githubusercontent.com/10592694/63914194-62d6c880-ca6d-11e9-8c2c-d094f366fa46.png)

#### Project version: `1`, Execute the app as: `Me`, Who has access to the app: `Anyone, even anonymous` and click Deploy
![image](https://user-images.githubusercontent.com/10592694/63914246-8dc11c80-ca6d-11e9-9c20-2298f9c101e1.png)
#### Remember your web app URL
![image](https://user-images.githubusercontent.com/10592694/63914366-f14b4a00-ca6d-11e9-9741-c9a8b4d620cf.png)

### 2.7. Publish > Register in Chrome Web Store
![image](https://user-images.githubusercontent.com/10592694/63917169-ffe92f80-ca74-11e9-91d1-acdc11974965.png)
#### Click Register Web App
![image](https://user-images.githubusercontent.com/10592694/63917624-fdd3a080-ca75-11e9-9f40-8003c112aea1.png)

#### If the Chrome Web Store domain and the Web app domain are different
#### Use Chrome Web Store domain
![image](https://user-images.githubusercontent.com/10592694/64416493-386eb600-d0d2-11e9-8077-e005ec4cf156.png)

### 2.8. Verify your Web App domain
#### Google Cloud > APIs & Services > Domain verification
![image](https://user-images.githubusercontent.com/10592694/63918585-e8f80c80-ca77-11e9-8ed1-cb49992f4606.png)

#### Type your Web App domain (or Web Store Domain) (erase /exec) and click add domain button
![image](https://user-images.githubusercontent.com/10592694/63918671-1644ba80-ca78-11e9-98ae-01a5e9ed24af.png)

![image](https://user-images.githubusercontent.com/10592694/63918743-3f654b00-ca78-11e9-8518-d3468638d913.png)


## 3. Setting Cloud Pub/Sub (https://cloud.google.com/pubsub/)
### 3.1. Creating Cloud Pub/Sub
#### Click Create Topic
![image](https://user-images.githubusercontent.com/10592694/63916042-85b7ab80-ca72-11e9-896f-72c9246a0393.png)
#### Topic Name : `gmailTrigger`
![image](https://user-images.githubusercontent.com/10592694/63916305-20b08580-ca73-11e9-876f-37e8ef25a0e8.png)

### 3.2. Setting Publisher
#### Select your topic and click View permissions
![image](https://user-images.githubusercontent.com/10592694/63916511-8a309400-ca73-11e9-8c28-4a4eeaf44232.png)
#### Click Add member button
<img src="https://user-images.githubusercontent.com/10592694/63916760-07f49f80-ca74-11e9-93a3-90395b2451aa.png" width="50%">

#### Name: `gmail-api-push@system.gserviceaccount.com`, Role: `Pub/Sub Publisher`
![image](https://user-images.githubusercontent.com/10592694/63916828-2c507c00-ca74-11e9-933e-d389541c0b57.png)

<img src="https://user-images.githubusercontent.com/10592694/63916930-628dfb80-ca74-11e9-930a-962096f032d9.png" width="50%">


### 3.3. Setting Subscription
#### Select your topic > Create subscription 
![image](https://user-images.githubusercontent.com/10592694/63918894-9834e380-ca78-11e9-8a91-5164045cbaec.png)

#### Subscription name: `appsScriptSub`, Delivery type: `Push`, Endpoint URL: `Your Web App URL` (or Web Store Domain)(include /exec), Subscription expiration: `Never expire` and click Create button
![image](https://user-images.githubusercontent.com/10592694/63922093-fa90e280-ca7e-11e9-9dd2-7ded3bd25213.png)

### 3.4 Copy your topic name and change the topic name value
![image](https://user-images.githubusercontent.com/10592694/64417590-5b9a6500-d0d4-11e9-8891-1ca5fdbd74d7.png)

### 3.5 Run enrollMail function to set a push notification watch on the given user mailbox.

![image](https://user-images.githubusercontent.com/10592694/64417838-cb105480-d0d4-11e9-856c-47602593c3e8.png)

#### If want to stop its notification, run stopMail function

 

### 2.4. Test the function
#### Select your function and click run button.
<img src="https://user-images.githubusercontent.com/10592694/63769312-79660e00-c90d-11e9-9184-5fc5936e20f1.png" width="50%">

#### Check your email channel
<img src="https://user-images.githubusercontent.com/10592694/63838021-863f3c00-c9b7-11e9-9463-264cfad157cf.png" width="50%">

```
var webhookUrl = "YOUR WEBHOOK URL";
var spreadsheetId = "YOUR SPREADSHEET ID";
var topicName = "YOUR TOPIC NAME";
var gmailId = "YOUR GMAIL ID";

function doPost(e) {
  var message = JSON.parse(e.postData.getDataAsString()).message;
  var historyId = getHistoryId();
  
  checkHistory(gmailId, historyId)
  return 200;
}

function getHistoryId() {
  var ss = SpreadsheetApp.openById(spreadsheetId)
  var sheet = ss.getSheets()[0];
  var values = sheet.getSheetValues(1, 1, 1, 1);
  var historyId = values[0][0]

  return historyId
}

function setHistoryId() {
  var historyId = enrollEmail();
  var ss = SpreadsheetApp.openById(spreadsheetId)
  var sheet = ss.getSheets()[0].clear();
  
  ss.appendRow([historyId]);
}

function enrollEmail() {
  var watchRes = Gmail.newWatchRequest();
  watchRes.labelIds = ["INBOX"];
  watchRes.labelFilterAction = "include";
  watchRes.topicName = topicName;
  
  var response =  Gmail.Users.watch(watchRes, gmailId);
  Logger.log(response)
  
  return response.historyId
}

function stopEmail() {
  var response =  Gmail.Users.stop(gmailId)
  Logger.log(response)
}

function checkHistory(userId, historyId) {
  var history = Gmail.Users.History.list('me', {startHistoryId:historyId}).history;
  if (history && history.length > 0) {
    if (history[history.length-1].messagesAdded) {
      sendEmail();
    };
  }
}

function sendEmail() {
  var messages = [];
  var threads = GmailApp.getInboxThreads(0, 1);
  
  messages = messages.concat(threads[0].getMessages())
  
  for (var i = 0; i < messages.length; i++) {
    var message = messages[i];
    Logger.log(message);

    var output = '*New Email*';
    output += '\n*from:* ' + message.getFrom();
    output += '\n*to:* ' + message.getTo();
    output += '\n*cc:* ' + message.getCc();
    output += '\n*date:* ' + message.getDate();
    output += '\n*subject:* ' + message.getSubject();
    output += '\n*body:* ' + message.getPlainBody();
    Logger.log(output);
    postMmost(output)
  }
}

function postMmost(msgBody){
  var payload = {
    "text" : msgBody,
    "icon_url" : "https://www.gstatic.com/images/icons/material/product/1x/gmail_64dp.png",
    "username" : "gmail",
  }

  var options = {
    "method" : "POST",
    "contentType" : "application/json",
    "payload" : JSON.stringify(payload)
  }

  var response = UrlFetchApp.fetch(webhookUrl, options);
  var content = response.getContentText("UTF-8");
}

```
#### Select enrollEmail function and click run button.
![image](https://user-images.githubusercontent.com/10592694/63923190-0ed5df00-ca81-11e9-95e3-02ee08147843.png)

#### Click review permissions button
![image](https://user-images.githubusercontent.com/10592694/63923023-c28a9f00-ca80-11e9-9ef8-02c379c9388c.png)

#### Click allow button
![image](https://user-images.githubusercontent.com/10592694/63923152-fe256900-ca80-11e9-948c-9945956cc491.png)

1. Webhook URL 생성
2. Google cloud Pub/Sub 생성 (Google Apps Script와 연결)
3. GAS 에 코드 복사
4. setHistoryId function을 실행하여 subscribe를 수행 및 return 되는 historyId를 google sheet에 저장
5. GAS 에서 setHistoryId를 1일마다 갱신하는 트리거를 추가 (Google sheets에 저장됨)
6. Gmail API를 통해 트리거가 될때마다 Google sheets에 저장된 historyId를 활용하여 이메일 기록들을 불러오며 마지막 history가 messagesAdded 이면 신규 메일이 도착했다는 의미, 메일함을 읽어와서 webhook로 전달