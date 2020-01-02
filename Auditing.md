The point of auditing is to make sure nobody puts anything in the Bat Computer they shouldn't (username and passwords, AWS keys, that sort of thing).

## Dumping

You can run `/alfred dump` to get a dump of the contents of all the projects to get a current snapshot of the contents of the Bat Computer. Note that this is not an "ephemeral" message. It'll be visible to anyone in the channel you run it in as opposed to `visible only to you`. So, probably only run it in a DM or in the Audit Channel (In the future this'll probably only be available in the Audit Channel ([issue](https://github.com/hectorscout/slack-alfred/issues/8))).

## Setting an Audit Channel

You can set a slack channel where Alfred will log all changes made to all projects.

You'll probably want this to be a small private channel.

To do this create/go to the channel you'd like to use as the audit channel and type:

- `/alfred auditchannel`

You'll also need to add the Alfred bot to the private channel so he has permission to post there.

- `/invite @alfred`

If you want to change the audit channel, you'll first need to release the current audit channel by running

- `/alfred releaseaudit`
  in the current audit channel. This is to ensure that no one can change the audit channel besides the few invited to the audit channel.

_*WARNING:* If you delete the audit channel without first releasing it, you won't be able to set a new audit channel unless you go into the DB and clear out the setting. Probably just release it first._
