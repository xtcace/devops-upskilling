# Intro to Git to GitHub — My Notes

## The core chain
edit -> git add -> git commit -> git push
Skipping any step means GitHub never sees it.

## Local vs remote
git init makes a repo only on my laptop.
git remote add origin only saves a URL - it does NOT create the repo on GitHub.
Create the empty repo on github.com first, then push.

## Key commands
git add .            stage all changes
git commit -m "msg"  save a snapshot
git push             send to GitHub
git status           where am I now
git log --oneline    history of commits
git remote -v        check origin URL
git checkout -b name new branch + switch

## Vim escape
Esc then :wq  = save and quit. There is no :mq.

## Errors I hit
repository not found      -> repo not made on GitHub / URL typo
remote origin already...  -> use git remote set-url
src refspec main...       -> no commit exists yet
failed to push some refs  -> URL typo or remote has work I don't

## Lesson
VS Code opening a file is not the same as the file having content.
Always: paste -> Ctrl+S -> confirm with: cat filename
