## Using the cloud version
Go to our [integration web page](http://coachbot.silasberger.ch/) and start chatting.

**Note:** Currently, the system regards every user as the same one. If you experience unexpected behavior, you can reset the context by sending `/reset`. The bot will be ready to start a conversation after that.

## Running the project

## Expected dialog flow
Any input will start the conversation. The bot will then ask you how you are feeling. Currently supported feelings are happy, sad/depressed, angry, and anxious (although the subsequent dialog is not yet implemented for anxious). All other inputs will trigger the bot to suggest you a lesson that he wants to teach you. You can accept or decline it.

At any point during a conversation, you can say that you want to change the subject or stop chatting. The bot will take appropriate action.

**Note:** After the bot has said goodbye, any new user input will start a new conversation.

## Limitations
- For testing purposes, the bot doesn't exclude a lesson (on CBT concepts) after it has been taught once. In a production version, the same lesson would not be taught twice.
- Although CoachBot brain fully works on a per-user basis, the system currently regards every user as the same one. If multiple users were to use CoachBot at the same time, this would lead to unexpected behavior. This is due to the fact that we do not yet identify a user on the integration web page, nor do we store user data yet.
- Due to our architecture, 1 request = 1 reply. If the bot has written something, you have to write next. The bot cannot initiate a conversation.

## Troubleshooting
- If you experience unexpected behavior, you can reset the context by typing `/reset`. The bot will then be ready to start a new conversation.
- If your first text messages doesn't get a response (i.e. times out), this may be due to the application going to sleep on Heroku. Just try again, and it should work. Maybe type `/reset` to be sure to start a fresh conversation.
- If you experience further difficulties (e.g. server crashes), contact Silas Berger (silas.berger@students.unibe.ch)