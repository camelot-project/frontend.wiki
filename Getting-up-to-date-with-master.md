To get your local copy of "frontend" up to date, do the following:

1. Check that your remotes are set up correctly.  Should look like this:

```
$ git remote -v

origin	git@github.com:adamginsburg/frontend.git (fetch)
origin	git@github.com:adamginsburg/frontend.git (push)
upstream	git@github.com:camelot-project/frontend.git (fetch)
upstream	git@github.com:camelot-project/frontend.git (push)
```

2. Check what branch you're on:

```
$ git branch
  feature_branch
* master
```

If you only have one branch, that's OK, but any changes you make should go on a different branch when possible (see below).  You should be on master now (there should be a * next to master)

3. "Pull" the changes from master

```
$ git pull upstream master
From github.com:camelot-project/frontend
 * branch            master     -> FETCH_HEAD
Already up-to-date.
```