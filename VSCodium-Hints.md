This is a collection of hints and reminders for dealing with small annoyances that crop up when using VSCodium for site development.

# gpg: can't connect to the agent: IPC connect call failed
Occasionally on Windows, attempting to check in changes to github signed with a pgp key will fail with this message. This is because gpg4win is not starting the daemon on windows boot (sometimes). This can be fixed by running the following command in any cmd window:

```bash
gpg-agent --daemon
```

*[source](https://stackoverflow.com/questions/46673717/gpg-cant-connect-to-the-agent-ipc-connect-call-failed)*