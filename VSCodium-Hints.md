This is a collection of hints and reminders for dealing with small annoyances that crop up when using VSCodium for site development.

# gpg: can't connect to the agent: IPC connect call failed
Occasionally on Windows, attempting to check in changes to github signed with a pgp key will fail with this message. This is because gpg4win is not starting the daemon on windows boot (sometimes). This can be fixed by running the following command in any cmd window:

```bash
gpg-agent --daemon
```

*[source](https://stackoverflow.com/questions/46673717/gpg-cant-connect-to-the-agent-ipc-connect-call-failed)*

# Git errors after updating GnuPG
When you install a new version of gpg4win you might get one of the following errors:
```
error: cannot spawn C:\Program Files\GnuPG\bin: Permission denied
```
or
```
error: cannot spawn C:\Program Files\GnuPG\bin: Permission denied
```
The solution is to reinstall the gpg executable in git as follows:
```bash
git config --global gpg.program "/c/Program Files (x86)/GnuPG/bin/gpg.exe"
```
*[source](https://gist.github.com/BoGnY/f9b1be6393234537c3e247f33e74094a)*