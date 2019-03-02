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

## Make forked master on GitHub even with source project master.

1. Change to clone folder.
2. `git fetch upstream`
3. `git checkout master`
4. `git merge upstream/master`
5. `git push origin master`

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
https://samwize.com/2014/01/15/how-to-remove-a-commit-that-is-already-pushed-to-github/
git checkout .......
git reset 0f322b3 --hard
git push origin -f
# References

- https://help.github.com/articles/fork-a-repo/
- https://help.github.com/articles/syncing-a-fork/
- https://help.github.com/articles/pushing-to-a-remote/
- [Merging vs. Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
