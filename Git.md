https://git-scm.com/book/en/v2/Git-Branching-Rebasing

# Rebase

Commits have been made to two different branches.

```
Simple divergent history

             C4  <-- experiment
            /
C0---C1---C2--C3 <-- master
```

Checkout the experiment branch and the rebase it onto the master.

```
git checkout experiment
git rebase master
```

```
Rebasing the change introduced in C4 onto C3

                 C4'  <-- experiment
                /
C0---C1---C2--C3      <-- master
```

Can now go back to the master branch and do a fast-forward merge.

```
git checkout master
git merge experiment
```

```
Fast-forwarding the master branch

C0---C1---C2--C3--C4' <-- master & experiment
```

## Abort

```
git rebase --abort
```
