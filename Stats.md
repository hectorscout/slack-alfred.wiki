Alfred keeps track of some usage statistics. These could be leveraged as encouragement for users to keep content updated, to see which projects are most popular, or to prove that people are indeed using Alfred.

## Slash Command
You can run the `/alfred stats` command anywhere in your environment to get a summary of the most searched projects and most active users. The initial summary will be for the past 24 hours. You can change that date range using the provided dropdown.

## Data
A lookup is recorded anytime a user clicks on a project name from the list of projects (either on the Home Tab or after running `/alfred`) or if a user access a project directly using `/alfred project name`.

The DB only stores the project name, a timestamp, and the slack user ID. There's no actual personal data stored.