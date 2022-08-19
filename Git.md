https://git-scm.com/book/en/v2/Git-Branching-Rebasing

# Rebase

Commits have been made to two different branches.

```
Simple divergent history

             C4  <-- update
            /
C0---C1---C2--C3 <-- master
```

Checkout the update branch and the rebase it onto the master.

```
git checkout update
git rebase master
```

```
Rebasing the change introduced in C4 onto C3

                 C4'  <-- update
                /
C0---C1---C2--C3      <-- master
```

Can now go back to the master branch and do a fast-forward merge.

```
git checkout master
git merge update
```

```
Fast-forwarding the master branch

C0---C1---C2--C3--C4' <-- master & update
```

## Abort

```
git rebase --abort
```
