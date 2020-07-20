
# Adding PR Reminders to your Repo 

## How do I install it?
[Create a webhook for your MS Teams team](https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/connectors-using#:~:text=In%20Microsoft%20Teams%2C%20choose%20More,the%20webhook%2C%20and%20choose%20Create.)

[Create an encrypted secret for your repository](https://docs.github.com/en/actions/configuring-and-managing-workflows/creating-and-storing-encrypted-secrets#creating-encrypted-secrets-for-a-repository) named secrets.TEAMS_WEBHOOK and the value as the URL for your webhook. 

Create reminders.yml as a new workflow under your repository's Actions
   ```
name: PRs reviews reminder
on:
  schedule:
    # Every weekday every 2 hours during working hours, send notification 
    - cron: "0 8-17/2 * * 1-5"
jobs:
  pr-reviews-reminder:
    runs-on: ubuntu-latest
    steps:
    - uses: DavideViolante/pr-reviews-reminder-action@v1.3.0
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      with:
        webhook-url: ${{ secrets.TEAMS_WEBHOOK }}
        provider: 'msteams'
   ``` 

### Author
- [DavideViolante](https://github.com/DavideViolante/pr-reviews-reminder-action)