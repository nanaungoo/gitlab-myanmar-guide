# Git အမိန့်ပေး အခြေခံများ

## 📌 အကျဉ်းချုပ်

Git မှာ အသုံးအများဆုံး command များကို အဆင့်ဆင့် လေ့လာကြပါစို့။

---

## 1️⃣ git init — Repository အသစ် ဖန်တီးခြင်း

Folder တစ်ခုကို Git repository အဖြစ် ပြောင်းလဲပါတယ်။

```bash
# ဖိုလ်ဒါအသစ် ဖန်တီးပြီး repository စတင်ခြင်း
mkdir my-project
cd my-project
git init
```

ထွက်လာမယ့် ရလဒ်:

```
Initialized empty Git repository in /home/user/my-project/.git/
```

> `.git` ဆိုတဲ့ ဖိုလ်ဒါ ပေါ်လာပါလိမ့်မယ်။ ဒါက Git ရဲ့ မှတ်တမ်း သိမ်းထားတဲ့ နေရာပါ။ **မဖျက်ပါနဲ့။**

---

## 2️⃣ git clone — Repository ကူးယူခြင်း

ရှိပြီးသား repository ကို ကိုယ့် computer ထဲ ကူးယူပါတယ်။

```bash
# HTTPS ဖြင့်
git clone https://gitlab.com/username/project.git

# SSH ဖြင့်
git clone git@gitlab.com:username/project.git

# ဖိုလ်ဒါအမည် သတ်မှတ်ပြီး clone
git clone https://gitlab.com/username/project.git my-folder
```

---

## 3️⃣ git status — အခြေအနေ ကြည့်ခြင်း

Repository ရဲ့ လက်ရှိ အခြေအနေကို ပြပေးပါတယ်။

```bash
git status
```

### ထွက်လာမယ့် ရလဒ် အမျိုးအစားများ:

```
# Untracked files (Git မသိသေးတဲ့ ဖိုင်များ)
Untracked files:
  new-file.txt

# Modified files (ပြင်ဆင်ထားတဲ့ ဖိုင်များ)
Changes not staged for commit:
  modified:   existing-file.txt

# Staged files (commit ရန် အသင့်ဖြစ်နေတဲ့ ဖိုင်များ)
Changes to be committed:
  new file:   staged-file.txt
```

---

## 4️⃣ git add — Staging Area ထဲ ထည့်ခြင်း

ပြင်ဆင်ထားတဲ့ ဖိုင်တွေကို commit ရန် ပြင်ဆင်ပေးပါတယ်။

```bash
# ဖိုင်တစ်ဖိုင်တည်း ထည့်ရန်
git add filename.txt

# ဖိုင်အများအပြား ထည့်ရန်
git add file1.txt file2.txt file3.txt

# ဖိုလ်ဒါတစ်ခုလုံး ထည့်ရန်
git add folder-name/

# ပြောင်းလဲမှု အားလုံး ထည့်ရန်
git add .
git add -A
git add --all
```

### git add . vs git add -A

| Command | သက်ရောက်မှု |
|---------|------------|
| `git add .` | လက်ရှိ ဖိုလ်ဒါနှင့် အတွင်းပိုင်း ဖိုလ်ဒါများ |
| `git add -A` | repository တစ်ခုလုံး |

---

## 5️⃣ git commit — မှတ်တမ်းတင်ခြင်း

Staging area ထဲက ပြောင်းလဲမှုတွေကို repository ထဲ သိမ်းပါတယ်။

```bash
# commit message နဲ့ မှတ်တမ်းတင်ခြင်း
git commit -m "ပြင်ဆင်ထားတဲ့ အကြောင်းအရာ"

# ဥပမာ
git commit -m "Add user login feature"
git commit -m "Fix bug in payment calculation"
git commit -m "Update README documentation"
```

### Commit Message ရေးပုံ အကြံပြုချက်

```
# ကောင်းတဲ့ commit message
git commit -m "Add user authentication with JWT"

# မကောင်းတဲ့ commit message ❌
git commit -m "fix stuff"
git commit -m "update"
git commit -m "asdfgh"
```

**Commit message စည်းမျဉ်း:**
- **ပထမစာကြောင်း**: အကျဉ်းချုပ် (50 စာလုံးထက် မပိုရ)
- **ဒုတိယစာကြောင်း**: အသေးစိတ် ရှင်းလင်းချက် (လိုအပ်ပါက)
- **အမျိုးအစား** ဖော်ပြပါ: `Add:`, `Fix:`, `Update:`, `Remove:`

---

## 6️⃣ git log — မှတ်တမ်း ကြည့်ရှုခြင်း

Commit မှတ်တမ်းများကို ကြည့်ရှုပါတယ်။

```bash
# မှတ်တမ်း ပြည့်ပြည့်စုံစုံ
git log

# အကျဉ်းချုပ် ပုံစံ
git log --oneline

# နောက်ဆုံး 5 ခု
git log -5

# Graph ပုံစံဖြင့်
git log --oneline --graph --all

# ပြောင်းလဲမှု ပါ ပြရန်
git log -p

# ရက်စွဲဖြင့် ပြရန်
git log --format="%h %ad %s" --date=short
```

### git log --oneline ရလဒ် ဥပမာ

```
a1b2c3d Add user login feature
e4f5g6h Fix database connection issue
i7j8k9l Initial project setup
```

---

## 7️⃣ git diff — ကွဲပြားမှု ကြည့်ခြင်း

ဖိုင်တွေရဲ့ ပြောင်းလဲမှုကို ကြည့်ရှုပါတယ်။

```bash
# Working directory vs Staging area
git diff

# Staging area vs Repository (last commit)
git diff --staged
git diff --cached

# ဖိုင်တစ်ဖိုင်တည်း ကြည့်ရန်
git diff filename.txt

# Commit နှစ်ခု ကြား ကွဲပြားမှု
git diff commit1 commit2

# Branch နှစ်ခု ကြား
git diff main..feature-branch
```

---

## 8️⃣ .gitignore — ဖိုင်များ လျစ်လျူရှုခြင်း

Git ကို လျစ်လျူရှုသင့်တဲ့ ဖိုင်တွေကို သတ်မှတ်ပေးပါတယ်။

`.gitignore` ဖိုင် ဖန်တီးပြီး ထည့်ပါ:

```gitignore
# မှတ်ချက် — # ဖြင့် စပါ

# OS files
.DS_Store
Thumbs.db

# Editor files
*.swp
*.swo
.vscode/
.idea/

# Build outputs
*.o
*.class
*.pyc
dist/
build/

# Dependencies
node_modules/
vendor/

# Environment
.env
.env.local

# Logs
*.log
logs/
```

### .gitignore Pattern များ

| Pattern | အဓိပ္ပာယ် |
|---------|----------|
| `*.txt` | .txt ဖြင့် ဆုံးတဲ့ ဖိုင်အားလုံး |
| `!important.txt` | ဒီဖိုင်ကို မလျစ်လျူရှုရ (ခြွင်းချက်) |
| `/logs` | root ဖိုလ်ဒါရဲ့ logs ဖိုလ်ဒါ |
| `logs` | ဘယ်နေရာမှာမဆို logs အမည်ရှိတဲ့ ဖိုလ်ဒါ |
| `doc/*.pdf` | doc/ ထဲက pdf ဖိုင်များ |
| `doc/**/*.pdf` | doc/ နှင့် အတွင်းပိုင်း ဖိုလ်ဒါ အားလုံးထဲက pdf ဖိုင်များ |

---

## 9️⃣ git remote — Remote Repository ချိတ်ဆက်ခြင်း

Local repository ကို remote server (GitLab) နဲ့ ချိတ်ဆက်ပေးပါတယ်။

```bash
# remote စစ်ဆေးခြင်း
git remote -v

# remote ထပ်ထည့်ခြင်း
git remote add origin https://gitlab.com/username/project.git

# remote အမည် ပြောင်းခြင်း
git remote rename origin upstream

# remote ဖျက်ခြင်း
git remote remove upstream
```

---

## 🔟 git push — Remote သို့ ပို့ခြင်း

Local commit တွေကို remote repository ထဲ ပို့ပေးပါတယ်။

```bash
# ပထမဆုံး အကြိမ်
git push -u origin main

# နောက်ပိုင်း
git push

# Branch တစ်ခု ပို့ရန်
git push origin feature-branch

# Force push (⚠️ သတိထားပါ)
git push --force
```

---

## 1️⃣1️⃣ git pull — Remote မှ ဆွဲယူခြင်း

Remote repository က အသစ်တွေကို local ထဲ ယူပေးပါတယ်။

```bash
# pull = fetch + merge
git pull

# rebase ဖြင့် pull
git pull --rebase

# specific branch
git pull origin main
```

---

## 1️⃣2️⃣ git fetch — Remote အခြေအနေ စစ်ဆေးခြင်း

Remote က ပြောင်းလဲမှုတွေကို ဆွဲယူပေမယ့် local branch ထဲ merge မလုပ်ပါ။

```bash
# fetch လုပ်ပြီး ဘာပြောင်းလဲလဲ ကြည့်ရန်
git fetch
git log HEAD..origin/main

# fetch + prune (ဖျက်ပြီးသား remote branch များ ရှင်းလင်း)
git fetch --prune
```

---

## 🔄 Typical Workflow

```
1. git pull                    ← အသစ်တွေ ယူပါ
2. ဖိုင်တွေ ပြင်ဆင်ပါ           ← ကုဒ် ရေးပါ
3. git add .                   ← staging area ထဲ ထည့်ပါ
4. git commit -m "message"     ← မှတ်တမ်းတင်ပါ
5. git push                    ← remote ထဲ ပို့ပါ
```

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  git pull │────→│ ပြင်ဆင်ရေး │────→│ git add  │────→│git commit│
└──────────┘     └──────────┘     └──────────┘     └──────────┘
                                                        │
                                                        ▼
                                                   ┌──────────┐
                                                   │ git push │
                                                   └──────────┘
```

---

## 📝 အနှစ်ချုပ်

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `git init` | repository အသစ် ဖန်တီး |
| `git clone` | repository ကူးယူ |
| `git status` | အခြေအနေ ကြည့် |
| `git add` | staging area ထဲ ထည့် |
| `git commit` | မှတ်တမ်းတင် |
| `git log` | မှတ်တမ်း ကြည့် |
| `git diff` | ကွဲပြားမှု ကြည့် |
| `git push` | remote ထဲ ပို့ |
| `git pull` | remote မှ ယူ |
| `git fetch` | remote အခြေအနေ စစ် |
| `.gitignore` | ဖိုင်များ လျစ်လျူရှု |

---

**နောက်အခန်း**: [GitLab ဆိုတာ ဘာလဲ? →](./04-what-is-gitlab.md)
