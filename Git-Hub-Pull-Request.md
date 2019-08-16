## Fork Repository

1. On GitHub, navigate to target repository.
2. In the top-right corner of the page, click **Fork**.
3. Create local clone of fork.

   ```sh
   git clone https://github.com/YOUR_USERNAME/YOUR_FORK.git
   ```

## Configure Git

1. Change to clone folder.
2. `git remote -v`

   ```sh
   origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
   origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
   ```

3. `git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git`

4. `git remote -v`

   ```sh
   origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
   origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
   upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)
   upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)
   ```

## Create branch for Pull Request

- Use vscode.
- Select a ref to create a new branch from: HEAD

## Make forked master on GitHub even with source project master.

1. Change to clone folder.
2. `git fetch upstream`
3. `git checkout master`
4. `git merge upstream/master`
5. `git push origin master`

## Rewriting the most recent commit message

https://help.github.com/en/articles/changing-a-commit-message

1. git commit --amend
2. git push origin --force

## Rebase branch using merge.

1. Open project in vscode.
2. Change to pull request branch.
3. In terminal: `git merge master`
4. Fix conflicts.
5. Commit the result.

## Rebase branch using rebase.

1. Open project in vscode.
2. Change to pull request branch.
3. In terminal: `git rebase master`
4. Fix conflicts.
5. Commit the result.

## Perform rebase in temporary branch

```sh
git checkput feature
git checkout -b temporary-branch
git rebase master
# [Clean up the history]
```

## Merge

Assume the following history exists and the current branch is "master":

```
      A---B---C topic
     /
D---E---F---G master
```

git merge topic

```
      A---B---C topic
     /         \
D---E---F---G---H master
```

'H' is a new commit with a log message from the user describing the changes.

## Rebase

Assume the following history exists and the current branch is "topic":

```
      A---B---C topic
     /
D---E---F---G master
```

git rebase master

```
              A'---B'---C' topic
             /
D---E---F---G master
```

## Reset to commit 0f322b3

https://samwize.com/2014/01/15/how-to-remove-a-commit-that-is-already-pushed-to-github/
git checkout .......
git reset 0f322b3 --hard
git push origin -f

## Merge commits

Keep the relative order the same to avoid merge problems. squash or fixup

```sh
git checkout issue-1480
# Switched to branch 'issue-1480'
# Your branch is up to date with 'origin/issue-1480'.
git rebase --interactive HEAD~3
git push origin --force
```

## Split commit

```sh
git checkout issue-1480
# Switched to branch 'issue-1480'
# Your branch is up to date with 'origin/issue-1480'.
git rebase --interactive HEAD~3
# hint: Waiting for your editor to close the file...
```

git-rebase-todo

```sh
pick 10412bc remove payload
pick ff4abf6 feat(Store): add action creator
pick 52999ad refactor(example-app): use action creators

# Rebase 7976c89..52999ad onto 7976c89 (3 commands)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup <commit> = like "squash", but discard this commit's log message
# x, exec <command> = run command (the rest of the line) using shell
# b, break = stop here (continue rebase later with 'git rebase --continue')
# d, drop <commit> = remove commit
# l, label <label> = label current HEAD with a name
# t, reset <label> = reset HEAD to a label
# m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
# .       create a merge commit using the original merge commit's
# .       message (or the oneline, if no original merge commit was
# .       specified). Use -c <commit> to reword the commit message.
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out

```

- Edit `pick 10412bc remove payload` to `edit 10412bc remove payload`.
- Close file.

```sh
git reset HEAD^
```

gives

```sh
M       modules/store/spec/action_creator.spec.ts
M       modules/store/src/action_creator.ts
M       modules/store/src/index.ts
M       projects/example-app/src/app/auth/actions/index.ts
M       projects/example-app/src/app/auth/effects/auth.effects.spec.ts
M       projects/example-app/src/app/auth/effects/auth.effects.ts
M       projects/example-app/src/app/auth/reducers/auth.reducer.spec.ts
M       projects/example-app/src/app/auth/reducers/auth.reducer.ts
M       projects/example-app/src/app/auth/reducers/index.ts
M       projects/example-app/src/app/auth/reducers/login-page.reducer.spec.ts
M       projects/example-app/src/app/auth/reducers/login-page.reducer.ts
M       projects/example-app/src/app/auth/services/auth-guard.service.spec.ts
M       projects/example-app/src/app/auth/services/auth-guard.service.ts
```

Use vscode to stage store files.

```sh
git commit -m "Store files"
```

Use vscode to stage example-app files.

```sh
git commit -m "Example-app files"
```

```sh
git rebase --continue
# Successfully rebased and updated refs/heads/issue-1480.
git push origin --force
```

# References

- https://help.github.com/articles/fork-a-repo/
- https://help.github.com/articles/syncing-a-fork/
- https://help.github.com/articles/pushing-to-a-remote/
- [Merging vs. Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
- https://help.github.com/en/articles/using-git-rebase-on-the-command-line
