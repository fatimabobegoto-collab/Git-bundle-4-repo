```bash
applelab@uok-i-mac22 Aziel  GIT % git init
Reinitialized existing Git repository in /Users/applelab/Desktop/Aziel  GIT/.git/
applelab@uok-i-mac22 Aziel  GIT % git clone https://github.com/fatimabobegoto-collab/Git-bundle-4-repo.git
fatal: destination path 'Git-bundle-4-repo' already exists and is not an empty directory.
applelab@uok-i-mac22 Aziel  GIT % ls -a
.                                       Git-exercise
..                                      git-survival
.git                                    Gym-Advanced-Git-Exercise-Solutions
Git-bundle-4-repo
applelab@uok-i-mac22 Aziel  GIT % cd Git-bundle-4-repo
applelab@uok-i-mac22 Git-bundle-4-repo % hit branch     
zsh: command not found: hit
applelab@uok-i-mac22 Git-bundle-4-repo % git branch
applelab@uok-i-mac22 Git-bundle-4-repo % git checkout -b main
Switched to a new branch 'main'
applelab@uok-i-mac22 Git-bundle-4-repo % git branch
applelab@uok-i-mac22 Git-bundle-4-repo % git remote remove origin
applelab@uok-i-mac22 Git-bundle-4-repo % git remote add origin https://github.com/fatimabobegoto-collab/Git-bundle-4-repo.git
applelab@uok-i-mac22 Git-bundle-4-repo % git branch -M main
applelab@uok-i-mac22 Git-bundle-4-repo % git remote -v
origin  https://github.com/fatimabobegoto-collab/Git-bundle-4-repo.git (fetch)
origin  https://github.com/fatimabobegoto-collab/Git-bundle-4-repo.git (push)
applelab@uok-i-mac22 Git-bundle-4-repo % touch homepage.html
applelab@uok-i-mac22 Git-bundle-4-repo % nano homepage.html
applelab@uok-i-mac22 Git-bundle-4-repo % git add homepage.html
applelab@uok-i-mac22 Git-bundle-4-repo % git commit -m "My first commit"
[main (root-commit) e6aa510] My first commit
 1 file changed, 13 insertions(+)
 create mode 100644 homepage.html
applelab@uok-i-mac22 Git-bundle-4-repo % git push -u origin main
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 365 bytes | 365.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/fatimabobegoto-collab/Git-bundle-4-repo.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
applelab@uok-i-mac22 Git-bundle-4-repo % git config --local user.name "Leiza"
applelab@uok-i-mac22 Git-bundle-4-repo % git config --local user.email "Leiza"
applelab@uok-i-mac22 Git-bundle-4-repo % git config --local user.email "fatimabobegoto@gmail.com"
applelab@uok-i-mac22 Git-bundle-4-repo % 
```
##bundle 4 exo 2
```bash 
applelab@uok-i-mac22 Git-bundle-4-repo % git branch
* main
applelab@uok-i-mac22 Git-bundle-4-repo % git checkout -b ft/footer
Switched to a new branch 'ft/footer'
applelab@uok-i-mac22 Git-bundle-4-repo % touch footer.html
applelab@uok-i-mac22 Git-bundle-4-repo % nano footer.html
applelab@uok-i-mac22 Git-bundle-4-repo % git add .
applelab@uok-i-mac22 Git-bundle-4-repo % git commit -m "first commit footer"
[ft/footer 81ef4c5] first commit footer
 1 file changed, 12 insertions(+)
 create mode 100644 footer.html
applelab@uok-i-mac22 Git-bundle-4-repo % nano footer.html
applelab@uok-i-mac22 Git-bundle-4-repo % git add .
applelab@uok-i-mac22 Git-bundle-4-repo % git commit -m "second commit"
[ft/footer dc2af67] second commit
 1 file changed, 1 insertion(+)
applelab@uok-i-mac22 Git-bundle-4-repo % git push -u origin ft/footer
fatal: unable to access 'https://github.com/fatimabobegoto-collab/Git-bundle-4-repo.git/': Failed to connect to github.com port 443 after 102 ms: Couldn't connect to server
applelab@uok-i-mac22 Git-bundle-4-repo % git push -u origin ft/footer
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 8 threads
Compressing objects: 100% (8/8), done.
Writing objects: 100% (9/9), 971 bytes | 971.00 KiB/s, done.
Total 9 (delta 2), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (2/2), done.
remote: 
remote: Create a pull request for 'ft/footer' on GitHub by visiting:
remote:      https://github.com/fatimabobegoto-collab/Git-bundle-4-repo/pull/new/ft/footer
remote: 
To https://github.com/fatimabobegoto-collab/Git-bundle-4-repo.git
 * [new branch]      ft/footer -> ft/footer
branch 'ft/footer' set up to track 'origin/ft/footer'.
applelab@uok-i-mac22 Git-bundle-4-repo % git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
applelab@uok-i-mac22 Git-bundle-4-repo % git checkout -b ft/squashing
Switched to a new branch 'ft/squashing'
applelab@uok-i-mac22 Git-bundle-4-repo % git merge --squash ft/footer
Updating e6aa510..dc2af67
Fast-forward
Squash commit -- not updating HEAD
 footer.html | 13 +++++++++++++
 1 file changed, 13 insertions(+)
 create mode 100644 footer.html
applelab@uok-i-mac22 Git-bundle-4-repo % git commit -m "feat: add footer component"
[ft/squashing 31eca3f] feat: add footer component
 1 file changed, 13 insertions(+)
 create mode 100644 footer.html
applelab@uok-i-mac22 Git-bundle-4-repo % git push
fatal: The current branch ft/squashing has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin ft/squashing

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.

applelab@uok-i-mac22 Git-bundle-4-repo % git commit --amend -m "footer changes squashing"
[ft/squashing adefcc3] footer changes squashing
 Date: Thu Jun 25 13:13:55 2026 +0200
 1 file changed, 13 insertions(+)
 create mode 100644 footer.html
applelab@uok-i-mac22 Git-bundle-4-repo % git push origin main
To https://github.com/fatimabobegoto-collab/Git-bundle-4-repo.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/fatimabobegoto-collab/Git-bundle-4-repo.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
applelab@uok-i-mac22 Git-bundle-4-repo % git pull origin main
remote: Enumerating objects: 10, done.
remote: Counting objects: 100% (10/10), done.
remote: Compressing objects: 100% (8/8), done.
remote: Total 8 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (8/8), 3.42 KiB | 437.00 KiB/s, done.
From https://github.com/fatimabobegoto-collab/Git-bundle-4-repo
 * branch            main       -> FETCH_HEAD
   e6aa510..ce8b121  main       -> origin/main
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint: 
hint:   git config pull.rebase false  # merge
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint: 
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
fatal: Need to specify how to reconcile divergent branches.
applelab@uok-i-mac22 Git-bundle-4-repo % git add .
applelab@uok-i-mac22 Git-bundle-4-repo % git commit -m "update"
On branch ft/squashing
nothing to commit, working tree clean
applelab@uok-i-mac22 Git-bundle-4-repo % git push
fatal: The current branch ft/squashing has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin ft/squashing

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.

applelab@uok-i-mac22 Git-bundle-4-repo % git push --set-upstream origin ft/squashing
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 462 bytes | 462.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
remote: 
remote: Create a pull request for 'ft/squashing' on GitHub by visiting:
remote:      https://github.com/fatimabobegoto-collab/Git-bundle-4-repo/pull/new/ft/squashing
remote: 
To https://github.com/fatimabobegoto-collab/Git-bundle-4-repo.git
 * [new branch]      ft/squashing -> ft/squashing
branch 'ft/squashing' set up to track 'origin/ft/squashing'.
```
