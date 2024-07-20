# Creation of GitHub App

For the bot to deploy the code on our repo we created a GitHub App to connect to our Probot code using Webhooks.

## To create a GitHub App

- go to the profile icon at the top right of your GitHub account.
- go to settings.
- click on the Developer setting.
- click on **New GitHub App** then fill in the fields,
     - GitHub App name.
     - Write a description
     - input an homepage URL. This will be your ngrok or smee.io URL
     - input a Webhook URL.
     - input a secret.
     - upload a logo we can use to identify the bot.
     - generate a private key.

- grant read and write access to the following Repository Permissions:
     - Pull Request.
     - Deployments.

- subscribe to the following events:
     - Pull request.
     - Pull request review.
     - Pull request review comment.
     - Pull request review thread.
     - Deployment status

- select where you want this app to be installed.

- click on the button Create GitHub App

## To see your app:

- click on settings

- click on the application

