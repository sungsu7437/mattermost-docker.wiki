# Integrating Mattermost Gmail with GAS(Google Apps Script) and webhook service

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
### 2.1. Google Sheets > Tools > Script editor
<img src="https://user-images.githubusercontent.com/10592694/63749649-d8645c80-c8e6-11e9-9920-ba21e0602437.png" width="50%">

<img src="https://user-images.githubusercontent.com/10592694/63750265-1dd55980-c8e8-11e9-8ae0-23f080b594a0.png" width="50%">

### 2.2. Fill out with following codes. Change `webhookUrl` variable as yours.

```
var webhookUrl = "{your webhook URL}";

function sendEmailToMmost() {
  Logger.log("\n Gmail Notification Begin \n");
  
  sendEmail();
  
  Logger.log("\n Finished! \n");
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

function postMmost(output){

  var payload = {
    'text': output,
    "icon_url" : "https://img.icons8.com/color/420/gmail.png",
    'username': 'gmail-bot',
  };
  var options = {
    "method" : "POST",
    "contentType" : "application/json",
    "payload" : JSON.stringify(payload)
  }

  var response = UrlFetchApp.fetch(webhookUrl, options);
  var content = response.getContentText("UTF-8");
}

```


### 2.4. Test the function
#### Select your function and click run button.
<img src="https://user-images.githubusercontent.com/10592694/63769312-79660e00-c90d-11e9-9184-5fc5936e20f1.png" width="50%">

#### Check your email channel
<img src="https://user-images.githubusercontent.com/10592694/63769409-b500d800-c90d-11e9-9593-55cf99ab3fcf.png" width="50%">

#### If you want to change usernames and picture icons like this 
<img src="https://user-images.githubusercontent.com/10592694/63821157-e1a50600-c986-11e9-8ef9-bc2ad9a6080e.png" width="50%">

#### System Console > Integrations > Integration Management
#### Enable integrations to override usernames : `true` 
#### Enable integrations to override profile picture icons : `true`
![image](https://user-images.githubusercontent.com/10592694/63821272-54ae7c80-c987-11e9-8ab2-b6f88ce9626e.png)
