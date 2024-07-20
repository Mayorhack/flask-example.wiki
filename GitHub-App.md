# Creation of GitHub App

For the bot to deploy the code on our repo we created a GitHub App to connect to our Porbote code using Webhooks.

To create a GitHub App

- go to the profile icon at the top right of your GitHub account.
- go to settings.

on the left side panel, click on the Developer setting

click on the button New GitHub App.

fill in the following input field:

GitHub App name

Write

Homepage URL. This will be your ngrok or smee.io URL

Webhook URL

Secret

upload a logo we can use to identify the bot.

generate a private key.

grant read and write access to the following Repository Permissions

Pull Request.

Deployments.

subscribe to the following events:

Pull request.

Pull request review.

Pull request review comment.

Pull request review thread.

Deployment status

select where you want this app to be installed.

click on the button Create GitHub App

Note:

Copy and paste your App ID, webhook URL, and webhook secret into a notepad

Your private key has been downloaded to your computer.

To see your app:

click on settings

click on application

At this point, you should see the bot you created.