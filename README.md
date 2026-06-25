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
