#### Here's all of commands this bot can using.  
![image](https://user-images.githubusercontent.com/34113239/172933230-48929629-3e9a-4c50-bc80-4896e65e7ef4.png)
#### Utils
* ping: Reply "Pong!" and get the bot's delay.  
![image](https://user-images.githubusercontent.com/34113239/172933474-baccaeb9-0b6e-475c-8ae2-1dcb533db041.png)
#### Controller
* start: Start a queue in current guild's **stage** channel.  
It require a option call "stage channel".  
This option's type is channel.  
![image](https://user-images.githubusercontent.com/34113239/172934137-bfa778d4-438c-420d-84ce-216ec607deb3.png)  
If you try to using a channel which not a stage channel will get a error message.  
![image](https://user-images.githubusercontent.com/34113239/172934228-0ce392ca-99a0-4c21-87ef-112201ce04c7.png)  
When command execute success will get this message  
![image](https://user-images.githubusercontent.com/34113239/173025453-6be1919f-f61e-4087-a2c5-e6a1b7fcfe47.png)  
It will creat a new thread in current channel.  
![image](https://user-images.githubusercontent.com/34113239/173025702-4f982444-c0d7-4558-9420-4327582c5d44.png)  
* stop: Stop the queue in current guild  
![image](https://user-images.githubusercontent.com/34113239/172934592-bc63cf02-f02e-4dc2-a8b9-2bfcf3e6a236.png)
* swap: Swap your order in the queue with other member who is in the queue.  
It require a option call "target".  
This option's type is member.  
![image](https://user-images.githubusercontent.com/34113239/172935044-cd142c6e-3368-4ead-b632-b0a4b86c40bd.png)  
If try to swap yourself will get this message.  
![image](https://user-images.githubusercontent.com/34113239/172935953-68957ec8-dea8-4947-9fa2-b46b6bb7cd14.png)  
If try to swap with someone who is singing will get this message.  
![image](https://user-images.githubusercontent.com/34113239/173028480-5d681a3e-2109-4801-b6e9-71bd567bac88.png)  
If try to swap with someone who not in the queue will get this message.  
![image](https://user-images.githubusercontent.com/34113239/173182195-d9042dad-b49a-4c27-8f7b-a5d9bd4a371c.png)  
When your command execute success will got this message.  
![image](https://user-images.githubusercontent.com/34113239/173179388-6c08aafb-ef4a-494a-a590-15f025bf6ffc.png)  
#### <span style="color:red">Owner only</span>
* shutdown: Shut the bot down...  
![image](https://user-images.githubusercontent.com/34113239/173182052-fa28ff6a-8557-4fbb-aa4f-12b39ca6ae4d.png)  
<span style="color:red">Only bot's author can use it.</span>  
<span style="color:red">**It's very important!!!**</span>
#### Add yourself to queue
**Please make sure you <span style="color:red">already</span> in the stage channel**  
Just mention the bot in the channel which trigger `start` command.  
Then you'll get this message.  
![image](https://user-images.githubusercontent.com/34113239/173182035-cdd2c99f-fb56-4c23-bfea-987d385cbf01.png)  
If you try to mention in other channel will get this message.  
![image](https://user-images.githubusercontent.com/34113239/173181998-80c11766-8346-40b6-9611-36c427222016.png)  
If you already in the queue will get this message.  
![image](https://user-images.githubusercontent.com/34113239/173182009-595b3081-0daf-4772-a368-a5fce037a145.png)  
#### What will happened when is your turn
You'll got this notification.  
![image](https://user-images.githubusercontent.com/34113239/173181873-f28a5241-b672-46de-b455-9f809be4f9c2.png)  
Just press `Accept` button then system will put you to speakers.
#### How swap system do
Swap system have two part,`swap command` and `confirm interaction`.  
When you using swap command, system will send a direct message to someone you ask.  
![image](https://user-images.githubusercontent.com/34113239/173181587-c2486824-34a3-4190-b7ed-bf6a7a94c549.png)  
Careful. If you get swap request only have **5 second** to make choice, if don't make any choice will skip this request.  
And than him/her will make a confirm interaction.  
When get yes, bot will reply you on direct message like this.  
![image](https://user-images.githubusercontent.com/34113239/173181709-6435a6c4-a8fc-4a0d-9728-859615ec63f5.png)  
Then system will swap your order.  
When get no, bot will reply you on direct message like this.  
![image](https://user-images.githubusercontent.com/34113239/173181727-75a52389-72c6-406d-8f56-f887d75af92a.png)  
#### How to switch to next one
When you finish your singing just press `Next one button` in queue list thread.  
![image](https://user-images.githubusercontent.com/34113239/173181824-b6db75f9-1ab7-4d5d-9108-edcac157929d.png)  
Then system will set your place into audience.
#### How to leave the queue
If you wanna leave the queue the most important is not your turn.  
When is your turn... Sorry but you must sing.  
If not your turn you can use `Remove From Queue button`,  
![image](https://user-images.githubusercontent.com/34113239/173181838-01f04567-2c5a-49cc-9347-c72ddc02e520.png)  
Then system will remove your order in queue.
