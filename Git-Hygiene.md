This guide assumes you're using git command line. GUI should work, just my process here. 

```
git clone https://github.com/kalebpomeroy/dtd.git
```

Any work you do after this should be in a new branch. Create a new branch:
```
git checkout -b kpom/thing-i-want-to-do
```
Using a separate branch for each feature helps keep the main branch clean and avoids conflicts with other contributors. It also makes it easy to do pull requests without needing a fork.

If you want to switch to a different branch, you'll need to commit, stash or undo any outstanding changes you have before hand. 
```
git checkout <branch_name>
```

Commit frequently. You can always squash too many commits together during a PR, but you can't split it later. Before running a commit, I like to run git status to see everything I changed. If I see something unexpected, I  use git diff to make sure nothing unexpected goes in.
```
git status
git diff
```
Once sure in what needs to be commited, stage the commit by adding files with git add. `.` adds everything in the current directory. 
```
git add . 
git status
git commit -m 'This is what I changed'
```

This creates the commit, but you haven't pushed it anywhere. It's still on your machine and nowhere else. You'll need to push it to github. 
```
git push origin head
```

This pushes to your branch on github. The last step of the process is creating a Pull Request (PR). That's done through the Github UI and starts a whole different part of the process. See [PR Process]