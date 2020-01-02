
# Getting Started with local development

## Postgres

Install and start PostgreSQL

- `brew install postgresql`
- `brew services start postgresql` (runs as a service)

Login to postgres

- `psql postgres`

Create a user and password and give them create database access

- `CREATE ROLE api_user WITH LOGIN PASSWORD 'password';`
- `ALTER ROLE api_user CREATEDB;`

Log out of the root user and log in to the newly created user.

- `\q`
- `psql -d postgres -U api_user`

Create a `slack_cache` database and connect to it

- `CREATE DATABASE slack_alfred;`
- `\c slack_alfred`

Create a `projects` table

```postgres
CREATE TABLE projects (
  ID SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  description VARCHAR(255) NOT NULL
);
```

and the other tables in https://github.com/hectorscout/slack-alfred...

## Environment Variables

Create a `.env` file with the following:

```
DB_USER=api_user
DB_PASSWORD=password
DB_HOST=localhost
DB_PORT=5432
DB_DATABASE=slack_alfred
SLACK_SIGNING_SECRET=<GET THIS FROM SLACK>
SLACK_ACCESS_TOKEN=<GET THIS FROM SLACK>
SLACK_BOT_ACCESS_TOKEN=<GET THIS FROM SLACK>
PORT=8080
```

## Running

Run the server
`npm run start:dev`

Setup ngrok (look it up)

`./ngrok http 8080` from wherever ngrok is...

If ngrok url is `https://24392a0c.ngrok.io`:

- Put `https://24392a0c.ngrok.io/slack/events` into the slash command's `Request URL` (you'll have to edit the command).
- Put `https://24392a0c.ngrok.io/slack/events` into the `Request URL` under `Interactive Components`.
- Put `https://24392a0c.ngrok.io/slack/events` into the `Request URL` under `Event Subscriptions`.
