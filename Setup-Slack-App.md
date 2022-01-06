Creating a Slack app (probably want to do this in a testing workspace for development)

For any of the urls below replace `<url-base>` with whatever your target url is. Probably something like `https://24392a0c.ngrok.io` for local dev using [ngrok](https://github.com/hectorscout/slack-alfred/wiki/Local-Development#running) or `https://some-alfred-app.herokuapp.com` for production using Heroku.

- Go to [api.slack.com/apps](https://api.slack.com/apps) and click `Create New App` (probably have to be signed in and stuff)
- Slash Commands
  - Create a slash command
  - Command: is whatever you want the command to be... (if you use something other than `/alfred` you'll need to modify [constants.js](https://github.com/hectorscout/slack-alfred/blob/master/src/constants.js). ([issue](https://github.com/hectorscout/slack-alfred/issues/7)))
  - Request URL: `<base-url>/slack/events`.
  - Short Description: `Ask Alfred about a project` or something
  - Usage Hint: `[project name]` I guess...
- Interactive Components
  - Turn them on
  - Request URL: `<base-url>/slack/events`
- Slack Bot
  - Create a slack bot. This is mostly used for its bot token.
- Install the app to your workspace in the Basic Information section
- Home Tab (as of Dec 2019 the Home Tab is in beta)
  - Goto `App Home`, sign up for beta, and turn on`Home Tab`
  - Goto `Event Subscriptions`
    - Enable events
    - Request URL: `<base-url>/slack/events`
    - In `Subscribe to bot events` click `Add Bot User Event` and subscribe to the `app_home_opened` event
    - Save them changes

## Custom Emojis

You'll want to set up some custom emojis in your workspace to make Alfred look his best

Add Custom Emojis or Add Aliases for the following:

- `alfred_add_new_link`
- `alfred_add_new_user`
- `alfred_add_new_channel`
- `alfred_add_new_section`
- `alfred_batsymbol`
- `alfred_delete`
- `alfred_edit`
- `alfred_move_down`
- `alfred_move_up`

Note: these are the defaults. You can change these in the [constants.js](https://github.com/hectorscout/slack-alfred/blob/master/src/constants.js). ([issue](https://github.com/hectorscout/slack-alfred/issues/7) file if you like.