 # I. Link Github with Pivotal Tracker Project Board

## Description

This is an outline of the steps taken to integrate Pivotal Tracker(PT) board with the Github repository.

This integration makes it possible for commits, PRs and branches in the GitHub repository to be automatically linked with the associated stories on the ```vali-ah``` PT board.


## Integration Setup

The following steps were taken to setup the integration:

1. Click the ```MORE``` tab on the project on PT board, then choose Integrations in the sidebar.
2. Select the ```Add an integration``` button at the top, then choose ```GitHub```.
3. Click the ```Authenticate your GitHub account``` button to connect your Github account.
4. Select ```Authorize pivotaltracker``` to complete the setup.


## Integration Configuration

The integration was then configured to work for ```vali-ah``` project by:

- Customizing the title and description.
- Selecting ```vali-ah``` under projects to modify.
- Selecting ```andela/vali-ah-backend``` under Github Organizations and Repositories.


# II. Link GitHub with Slack

## Description
Activities made on GitHub will automatically show up as updates in the dedicated Slack channel (vali-bots, same as the one used for the PT updates)

## Integration Steps
1. On the vali-bots channel, click the ```setting``` icon and select ```Add apps```.
2. Select ```Github Enterprise Server``` from the list displayed.
3. Clicking on ```Setting``` redirects to a new page
4. On this page, under the octocat image, click on the ```Add Configuration``` button
5. On the page that comes up, search for the vali-bots channel in the search field and click on the ```Add Github Integration```.
6. Copy the Webhook URL generated, proceed to Github, go to ```settings```, click on ```Webhooks``` and complete the process.

# III. Link Pivotal Tracker Board with Slack

## Description

Activities made on PT board will automatically show up as updates in the dedicated Slack channel (vali-bots, same as the one used for the GitHub updates)

## Integration Steps

The following steps were taken to setup the integration:

1. Add the Pivotal Tracker app to the dedicated Slack channel for bots (vali-bots)
2. Copy the generated Webhook URL
3. Navigate to the Project's PT Board and click the ```MORE``` tabs
4. On the Sidebar menu, Click the Webhooks menu
5. Add the generated Webhook URL into the input box at the Activity Web Hook


```PS: Ensure you have Owner/Admin access on the Project's Pivotal Tracker Board and GitHub```

## Reference:

- https://sparksolutions.co/2016/01/slack-integrations-guide-github-pivotal-tracker-circle-ci-heroku-rollbar/
- https://www.pivotaltracker.com/help/articles/github_integration/#how-to-create-a-github-integration



