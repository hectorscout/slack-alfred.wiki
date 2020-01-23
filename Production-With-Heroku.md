## Setup

Install the heroku cli, if you haven't

- `brew install heroku/brew/heroku`

Login

- `heroku login`

Create a heroku app

- `heroku create slack-alfred-something-unique`

### Heroku Postgres

In the Heroku web interface add Heroku Postgres to the app.

To check if it's there

- `heroku addons`

This should output something like `postgresql-something-00000` as your PostgreSQL instance.

You can login to this instance with

- `heroku pg:psql postgresql-something-00000 --app slack-alfred-something-unique`

- Just `heroku pg:psql` seems to also be working. Maybe after the first time? or if you only have one? idk.

To initialize the tables from the project root

- `cat init.sql | heroku pg:psql postgresql-something-00000 --app slack-alfred-something-unique`

Theoretically you can test it locally with
`heroku local web`
It'll probably take a bit of work to get that to actually work though...

### Environment Variables

In the Heroku web interface, go to the settings tab for your app.

There should already be a `DATABASE_URL` Config Var populated. The app will use this instead of the `DB_*` stuff we had in
the `.env` for development.

Add `SLACK_BOT_ACCESS_TOKEN` and `SLACK_SIGNING_SECRET` with the appropriate values from your slack app.

## Deploying to Heroku

- `heroku login`

login to the app...?

- `git push heroku master`

This will push, build, and deploy your app.

It should get deployed to something like `https://slack-alfred-something-unique.herokuapp.com`.

You can find this at the end of the build log (there's probably someplace better to find it, but idk)

Set this URL in your [slack app](https://github.com/hectorscout/slack-alfred/wiki/Setup-Slack-App).