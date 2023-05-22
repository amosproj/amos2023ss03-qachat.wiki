Author: Felix Nützel
Author: Erben Emanuel
Date: 19.05.2023

# SlackBot Configuration on Slack-Website
At the [Slack Api Website](https://api.slack.com/apps) Click on 'Create New App' and select 'From scratch'.
There you enter the Name of the App. In our case: 'QA Chat'. Then you need to select the workspace where the Slack Bot should be deployed to.

After this, the Slack Bot is created and needs to be configured. For that go to the settings page of your created app. In our case, this is [QAChat Settings](https://api.slack.com/apps/A057NUGLKSM). Here we can find the App Credentials and already some Tokens and Secrets one would need, to use a WebSocket to communicate with the Slack Bot. There we can also change the Display Information, that get shown as a description of the Slack Bot, when a user wants to add the app to his Slack.
On this page we also need to create a App-Level Token with the scope: 'connections:write'. After entering a name and saving it, you get displayed a token, that you also need for communication with the bot. You can also review this token when clicking on the name of the created token.

Now one can add features and functionality. Therefore click on the designated button on top of the page.
![image](https://github.com/amosproj/amos2023ss03-qachat/assets/29579705/b55a657f-4b48-4d45-ad76-d6c8b2d06420)


# SlackBot Configuration in Code