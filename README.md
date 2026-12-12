# Learning to break things, and how they're built

Notes from learning web development and offensive security side by side.

Every page follows the same format:

1. **Do this**: the commands and steps that worked, nothing else.
2. **Why**: how I got there, one line per step.
3. **If it doesn't work**: what to change on a different system.

Training machines and authorized labs only.

---

## 01. Setting up a pseudonymous GitHub account

**Goal:** publish security write-ups without exposing my real identity.

### Do this

1. Pick a handle you have never used anywhere else. No real name, business name, city or birth year in it.
2. Settings > Emails: turn on **Keep my email addresses private** and **Block command line pushes that expose my email**.
3. On the same page, copy your no-reply address (`ID+yourhandle@users.noreply.github.com`) and tell git to use it:
   
   Run the below git config commands in your computer terminal

   ```
   git config --global user.email "ID+yourhandle@users.noreply.github.com"
   git config --global user.name "yourhandle"
   ```

4. Make commits show UTC. Add this line to your shell profile (`~/.zshrc` or `~/.bashrc`), then open a new terminal:

   ```
   export TZ=UTC
   ```

5. Settings > Password and authentication: add a passkey, then download the recovery codes and store them offline.
6. Create a separate email account used only for recovery, verify it on GitHub, and set it as the **Backup email address**.
7. Settings > Sessions and Settings > Applications: remove anything you don't recognize.
8. Verify in a throwaway repo:

   ```
   mkdir ~/test-repo && cd ~/test-repo
   git init
   echo "test" > test.txt
   git add test.txt
   git commit -m "test"
   git log --format=fuller -1
   ```

   The author line should show your handle and the no-reply address. Both dates should end in `+0000`.

### Why

- **Handle:** the username is public and searchable. Reusing one links the account to everything else you've used it on.
- **Private email + blocked pushes:** the web setting alone doesn't cover commits made from your computer.
- **No-reply address in git config:** git stamps every commit with this email, and it is public forever once pushed.
- **UTC:** every commit records your timezone offset, which narrows down where you are.
- **Passkey:** it can't be captured by a fake login page the way a password can.
- **Recovery codes offline:** they are the way back in if the device holding your passkey is lost.
- **Separate recovery email:** it can reset your password, so it must not be tied to your name or business.
- **Sessions and Applications:** the quickest way to spot access you didn't grant.

### If it doesn't work

- **No-reply address not showing:** tick the privacy box first. Try the desktop layout. Or open `https://api.github.com/users/yourhandle` and use the number next to `"id"` as `ID`.
- **`fatal: not a git repository`:** `git log` only works inside a repo. Use the throwaway repo from step 8.
- **Dates end in `+0100` or `+0200`:** `TZ` isn't reaching git. Run `echo $TZ`. If it's empty, the `export` line is in a file your shell doesn't read. Check which shell you use with `echo $SHELL`.
- **Old email still appears in `git config --global --list`:** run the `git config --global` commands again. They overwrite.
- **Still wrong inside one repo:** it has its own setting. Run `git config --local --list`, then `git config --local --unset user.email` and the same for `user.name`.

### Mistakes I made

- I set the git email first, then changed my username. The no-reply address contains the username, so it changed too. Fix: re-run step 3 with the new address. Any commit made before the change keeps the old email, so change the handle before the first push.
- I published the first version with GitHub's web upload. Adding .patch to the end of the commit's URL showed a non-UTC offset in the date line, which is a leak. Web commits take the offset from the browser, so publish from the terminal instead. I made the repo private, deleted it, recreated it and pushed over SSH

### Before every commit

- Check screenshots and terminal output for hostnames, usernames, IP addresses, VPN details and open browser tabs.
- Never commit tokens, keys or passwords. Turn on secret scanning and push protection in the repo settings.

### Final notes
I am certain there are not only better ways to do this but also faster ones, these are just what I did. If I find better, faster ways to do this I will try my best to remember to update It here.