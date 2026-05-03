# Git Command Cheat Sheet

## 📌 အခြေခံ Commands

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `git init` | Repository အသစ် ဖန်တီး |
| `git clone <url>` | Repository ကူးယူ |
| `git status` | အခြေအနေ ကြည့် |
| `git add <file>` | Staging area ထဲ ထည့် |
| `git add .` | ပြောင်းလဲမှု အားလုံး ထည့် |
| `git commit -m "msg"` | မှတ်တမ်းတင် |
| `git commit -am "msg"` | add + commit (tracked files) |
| `git push` | Remote ထဲ ပို့ |
| `git pull` | Remote မှ ယူ |
| `git fetch` | Remote အခြေအနေ စစ် |

---

## 🌿 Branch Commands

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `git branch` | Branch များ ကြည့် |
| `git branch -a` | Branch အားလုံး (remote အပါအဝင်) |
| `git branch <name>` | Branch အသစ် ဖန်တီး |
| `git checkout <branch>` | Branch ပြောင်း |
| `git checkout -b <branch>` | Branch ဖန်တီး + ပြောင်း |
| `git switch <branch>` | Branch ပြောင်း (Git 2.23+) |
| `git switch -c <branch>` | Branch ဖန်တီး + ပြောင်း |
| `git branch -d <branch>` | Branch ဖျက် (merged) |
| `git branch -D <branch>` | Branch ဖျက် (force) |

---

## 🔀 Merge & Rebase

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `git merge <branch>` | Branch ပေါင်း |
| `git merge --squash <branch>` | Squash merge |
| `git rebase <branch>` | Rebase |
| `git rebase -i HEAD~n` | Interactive rebase |
| `git merge --abort` | Merge ပယ်ဖျက် |
| `git rebase --abort` | Rebase ပယ်ဖျက် |
| `git rebase --continue` | Conflict ပြီးနောက် ဆက် |

---

## ↩️ Undo & Reset

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `git reset --soft HEAD~1` | Commit ဖျက် (changes ထား) |
| `git reset --mixed HEAD~1` | Commit ဖျက် (unstage) |
| `git reset --hard HEAD~1` | Commit ဖျက် (changes ပါ ဖျက်) ⚠️ |
| `git revert <hash>` | Commit ပြန်ပြင် (new commit) |
| `git checkout -- <file>` | ဖိုင်ပြန်ပြင် |
| `git restore <file>` | ဖိုင်ပြန်ပြင် (Git 2.23+) |
| `git reflog` | Reference log ကြည့် |

---

## 📦 Stash

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `git stash` | Changes ယာယီသိမ်း |
| `git stash push -m "msg"` | Message ထည့်ပြီး stash |
| `git stash list` | Stash များ ကြည့် |
| `git stash pop` | Stash ပြန်ယူ + ဖျက် |
| `git stash apply` | Stash ပြန်ယူ (မဖျက်) |
| `git stash drop` | Stash ဖျက် |
| `git stash clear` | Stash အားလုံး ဖျက် |

---

## 📊 Log & Diff

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `git log` | Commit history |
| `git log --oneline` | အကျဉ်းချုပ် |
| `git log --graph --all` | Graph ပုံစံ |
| `git log -n 5` | နောက်ဆုံး 5 ခု |
| `git log --author="name"` | Author အလိုက် |
| `git diff` | Working vs Staging |
| `git diff --staged` | Staging vs Last commit |
| `git diff branch1..branch2` | Branch နှစ်ခု ကွဲပြား |

---

## 🔗 Remote

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `git remote -v` | Remote များ ကြည့် |
| `git remote add origin <url>` | Remote ထည့် |
| `git remote rename <old> <new>` | Remote အမည် ပြောင်း |
| `git remote remove <name>` | Remote ဖျက် |
| `git push -u origin <branch>` | Push + upstream set |
| `git push --force` | Force push ⚠️ |
| `git push --force-with-lease` | Safe force push |

---

## 🏷️ Tag

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `git tag` | Tags ကြည့် |
| `git tag v1.0.0` | Tag ဖန်တီး |
| `git tag -a v1.0.0 -m "msg"` | Annotated tag |
| `git push origin v1.0.0` | Tag push |
| `git push origin --tags` | Tags အားလုံး push |

---

## 🔧 Config

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `git config --global user.name "name"` | အမည် သတ်မှတ် |
| `git config --global user.email "email"` | Email သတ်မှတ် |
| `git config --global init.defaultBranch main` | Default branch |
| `git config --list` | Config အားလုံး ကြည့် |
| `git config --global core.editor "code"` | Editor သတ်မှတ် |

---

## 🔍 Search & Cleanup

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `git grep "pattern"` | ကုဒ်ထဲ ရှာဖွေ |
| `git clean -fd` | Untracked ဖိုင်များ ဖျက် |
| `git gc` | Garbage collection |
| `git fsck` | Repository စစ်ဆေး |

---

## 💡 Tips

```bash
# Commit message ပြင်ဆင် (နောက်ဆုံး commit)
git commit --amend

# ဖိုင်တစ်ဖိုင်တည်း history ကြည့်
git log -p -- filename.txt

# Branch ဘယ် commit ကနေ ခွဲလဲ ကြည့်
git merge-base main feature-branch

# Commit count
git rev-list --count HEAD

# ဖိုင်အရွယ်အစား ကြည့်
git count-objects -vH
```
