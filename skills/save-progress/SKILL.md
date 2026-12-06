---
name: save-progress
description: Safely save my work - check it still works, save a checkpoint (commit), send it to GitHub (push) and back up my data file if there is one.
disable-model-invocation: true
---

Save my progress safely. I am not a programmer: tell me what you are doing in plain words.

1. **Check it still works.** If the project has automated tests, run them. If any fail,
   stop, explain in plain words what is failing and what you suggest, and do not save.
   If there are no tests, ask me to open the app and confirm my checklist still passes.
2. **Check what will be saved.** List the changed files with one plain sentence each.
   - If there is a data file or database file, make sure it is NOT in the list
     (it should be in `.gitignore`). If it is, stop and tell me.
   - If any file looks like a password, key or secret, stop and tell me.
   - If any file looks like real company data, stop and tell me.
3. **Ask me** for one short sentence describing what I did today. Suggest one.
4. **Save a checkpoint:** commit with that sentence as the message.
5. **Send it to GitHub:** push to the current branch.
   If the project is not on GitHub yet, offer to create a **private** repository first.
   If a push fails, explain why in plain words. Never use force.
6. **Back up the data** (only if there is a data file): copy it to the backup folder named in
   CLAUDE.md, adding today's date to the file name. If no backup folder is named, ask me for
   one and add it to CLAUDE.md.
7. Tell me in 2 to 3 sentences: what was saved, where the backup is (if any), and that
   everything worked.
