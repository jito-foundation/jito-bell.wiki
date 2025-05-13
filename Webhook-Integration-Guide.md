This guide provides step-by-step instructions for setting up webhooks with Discord, Slack, and Telegram to receive notifications from Jito Bell.

## Discord Webhook Setup
1. Open Discord and go to the server where you want to receive notifications
2. Find the channel you want to use
3. Right-click on the channel and select "Edit Channel"
4. Go to "Integrations" tab
<img src="https://github.com/user-attachments/assets/e18e83b7-4a5c-4bcb-9e46-500c50a9957e" width="500" height="300" alt="Discord Integrations Tab">

5. Click on "Webhooks"
<img src="https://github.com/user-attachments/assets/f9943cca-0e33-482a-9ce4-ece53e4496be" width="500" height="300" alt="Discord Webhooks Button">

6. Click "New Webhook"
<img src="https://github.com/user-attachments/assets/e9d1c376-a782-49c7-86ad-546c859b9f4b" width="500" height="300" alt="Discord New Webhook Button">

7. Name your webhook and set an avatar (optional)
<img src="https://github.com/user-attachments/assets/86b7d34c-ed36-4d62-a8f8-35e1964dbde2" width="500" height="300" alt="Discord Webhook Configuration">

8. Click "Copy Webhook URL" - you'll need this for your code

## Slack Webhook Setup
1. Go to your Slack workspace and create a new app at https://api.slack.com/apps
2. Click "Create New App" → "From scratch"
<img src="https://github.com/user-attachments/assets/5f33d16d-c0f0-4200-8038-a03c24dc1cb6" width="500" height="300" alt="Slack From Scratch Option">

3. Name your app (e.g., "Jito Bell") and select your workspace
<img src="https://github.com/user-attachments/assets/c3015181-7322-4927-a6ca-cb0282213f93" width="500" height="300" alt="Slack App Configuration">

4. Once created, go to "Incoming Webhooks" in the sidebar
<img src="https://github.com/user-attachments/assets/e83cc802-1216-44fd-b11e-9b3f23590446" width="500" height="300" alt="Slack Incoming Webhooks Menu">

5. Toggle "Activate Incoming Webhooks" to on
6. Click "Add New Webhook to Workspace"
7. Choose the channel you want to post to
8. Copy the webhook URL provided

## Telegram Webhook Setup

### Step 1: Create a Telegram Bot

1. Open the Telegram app and search for "@BotFather"
2. Start a chat with BotFather and send the command `/newbot`
3. Follow the prompts to name your bot (e.g., "Jito Bell Bot")
4. Choose a username for your bot (must end with "bot", e.g., "JitoBellBot")
5. Once created, BotFather will provide a bot token - save this securely

### Step 2: Create a Telegram Channel or Group

1. Create a new channel or group in Telegram where notifications will be sent
2. Make your bot an administrator of the channel/group
    - For channels: Got to channel info -> Administrators -> Add Administrator -> search for your bot
    - For groups: Go to group info -> Administrators -> Add Admin -> search for your bot
3. Give the bot permission to post messages

### Step 3: Get Chat ID
#### For a channel:

1. Post any message to the channel
2. Visit https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates in your browser (replace <YOUR_BOT_TOKEN> with your actual token)
3. Look for the "chat" object and note the "id" value (usually negative for channels, e.g., "-1001234567890")

#### For a group:

1. Add the bot to the group
2. Send a message in the group
3. Visit the same URL as above and find the "chat" object with the "id" value

### References
- https://core.telegram.org/api
