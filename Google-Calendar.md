# Setting Mattermost Google Calendar with webhook service
REF : https://grip.news/archives/1272

## 1. Creating Mattermost Webhook URL
### 1.1. Select Integrations
<img src="https://user-images.githubusercontent.com/10592694/63747570-6722aa80-c8e2-11e9-9fa4-a05378739be3.png" width="50%">

### 1.2. Click Incoming Webhook 
![image](https://user-images.githubusercontent.com/10592694/63747707-bd8fe900-c8e2-11e9-8f9f-9893c2039b3e.png)

### 1.3. Click Add Incoming Webhook
![image](https://user-images.githubusercontent.com/10592694/63748726-def1d480-c8e4-11e9-9af9-730bebbad9a6.png)

### 1.4. Configure the Webhook, check `Lock to this channel` and click save button
![image](https://user-images.githubusercontent.com/10592694/63749041-8a028e00-c8e5-11e9-84b4-0917c4a0c2c0.png)

Remember the Webhook URL
![image](https://user-images.githubusercontent.com/10592694/63749393-4f4d2580-c8e6-11e9-8307-5a9d8e92301c.png)

## 2. Set GAS(Google Apps Script)
### 2.1. Your Calendar > Settings and Sharing > Integrate calendar
<img src="https://user-images.githubusercontent.com/10592694/63768938-774f7f80-c90c-11e9-8b1a-88f2767be8d4.png" width="50%">

Get your Calendar Id
<img src="https://user-images.githubusercontent.com/10592694/63769087-dca37080-c90c-11e9-9416-e99398a146e0.png" width="50%">


### 2.2. https://script.google.com/home/start
Click `New script` button.



<img src="https://user-images.githubusercontent.com/10592694/64415412-2e4bb800-d0d0-11e9-9e55-6990b4953dbe.png" width="50%">

<img src="https://user-images.githubusercontent.com/10592694/63750265-1dd55980-c8e8-11e9-8ae0-23f080b594a0.png" width="50%">

### 2.3. Fill out with following codes. Change `calendarId`, `webhookUrl` variables as yours.

```
var calendarId = "{your calendar id}";
var webhookUrl = "{your webhook URL}";

function myFunction() {
  Logger.log("\n Event Notification Begin \n");
  
  listupTodayEvents(calendarId);
  Logger.log("\n Finished! \n");
}

function listupTodayEvents(cal_id){
  var currentDate = new Date(); 
  var cal = CalendarApp.getCalendarById(cal_id); 
  var events = cal.getEventsForDay(currentDate);
  var calName = cal.getName();
  var msgBody = "";  
  
  if(events.length == 0) {
    msgBody += "There are no events today"+ "\n";
  }
  else {
    for(var i=0; i < events.length; i++){
      msgBody += "##### "+ events[i].getTitle()+"\n";
      msgBody += "- "+Utilities.formatDate(events[i].getStartTime(),"GMT+0900","MMMM dd, yyyy HH mm a")+" ~ "+Utilities.formatDate(events[i].getEndTime(),"GMT+0900","MMMM dd, yyyy HH mm a")+"\n";
    }
  }
  Logger.log(msgBody);
  postMmost(msgBody, calName);
}

function postMmost(msgBody, calName){

  var payload = {
    "text" : msgBody,
    "icon_url" : "https://img.icons8.com/color/420/google-calendar.png",
    "username" : calName,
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

### 2.4. Test the function
#### Select your function and click run button.
<img src="https://user-images.githubusercontent.com/10592694/63769312-79660e00-c90d-11e9-9184-5fc5936e20f1.png" width="50%">

#### Check your schedule channel
<img src="https://user-images.githubusercontent.com/10592694/63769409-b500d800-c90d-11e9-9593-55cf99ab3fcf.png" width="50%">

#### If you want to change usernames and picture icons like this 
<img src="https://user-images.githubusercontent.com/10592694/63821157-e1a50600-c986-11e9-8ef9-bc2ad9a6080e.png" width="50%">

#### System Console > Integrations > Integration Management
#### Enable integrations to override usernames : `true` 
#### Enable integrations to override profile picture icons : `true`
![image](https://user-images.githubusercontent.com/10592694/63821272-54ae7c80-c987-11e9-8ab2-b6f88ce9626e.png)

## 3. Setting trigger
### 3.1. Edit > Current project's triggers
<img src="https://user-images.githubusercontent.com/10592694/63770323-e67aa300-c90f-11e9-95a5-de580c1a63f9.png" width="50%">

#### Click `Add Trigger` button
![image](https://user-images.githubusercontent.com/10592694/63769812-b54da300-c90e-11e9-8686-c3c5dd6c06d8.png)

#### Select `Time-driven` for event source, `Day timer` for type of time based trigger, and `7am to 8am` for time of day
<img src="https://user-images.githubusercontent.com/10592694/63769912-f04fd680-c90e-11e9-9423-ef20041d39a1.png" width="70%">