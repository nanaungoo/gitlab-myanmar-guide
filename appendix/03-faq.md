# အမေးအဖြေ (FAQ)

## 🔤 Git အခြေခံ

### Q: Git နဲ့ GitLab ဘာကွာလဲ?

**A**: Git က version control system (tool) ဖြစ်ပြီး GitLab က Git repository hosting + DevOps platform ဖြစ်ပါတယ်။ Git က local tool, GitLab က online service ပါ။

---

### Q: git pull နဲ့ git fetch ဘာကွာလဲ?

**A**:
- `git fetch` — remote က ပြောင်းလဲမှုတွေကို ဆွဲယူပေမယ့် local branch ထဲ merge မလုပ်ပါ
- `git pull` — fetch + merge ဖြစ်ပြီး local branch ထဲ ချက်ချင်း ပေါင်းထည့်ပါတယ်

---

### Q: git add . နဲ့ git add -A ဘာကွာလဲ?

**A**:
- `git add .` — လက်ရှိ ဖိုလ်ဒါနှင့် အတွင်းပိုင်း ဖိုလ်ဒါများ
- `git add -A` — repository တစ်ခုလုံး

ပုံမှန်အားဖြင့် ကွဲပြားမှု မရှိပါ။ Root directory ထဲကနေ run ရင် တူပါတယ်။

---

### Q: Merge နဲ့ Rebase ဘယ်ဟာ သုံးသင့်လဲ?

**A**:
- **Merge** — shared branch အတွက် ပိုလုံခြုံ, history အပြည့်အစုံ
- **Rebase** — local feature branch အတွက်, history သပ်ရပ်

အစပိုင်း လေ့လာသူအနေနဲ့ **Merge ကိုပဲ သုံးပါ** ။ Rebase က ပိုခက်ပါတယ်။

---

### Q: Commit message ဘယ်လို ရေးသင့်လဲ?

**A**:

```
# ကောင်းတဲ့ ပုံစံ
Add: user authentication feature
Fix: login button not responding
Update: README with setup instructions
Remove: deprecated API endpoints

# မကောင်းတဲ့ ပုံစံ ❌
fix stuff
update
asdfgh
```

---

## 🟣 GitLab အကြောင်း

### Q: GitLab Free plan မှာ ဘာတွေ ရလဲ?

**A**:
- Private/public repository အကန့်အသတ်မရှိ
- CI/CD minutes: 400/month (shared runner)
- 5 user အထိ per namespace
- 10 GB storage per project

---

### Q: GitLab မှာ GitHub က project ဘယ်လို ယူမလဲ?

**A**:

1. GitLab > **New project** > **Import project**
2. **GitHub** ရွေးပါ
3. GitHub account ချိတ်ဆက်ပါ
4. ယူဆောင်မယ့် project ရွေးပါ
5. **Import** နှိပ်ပါ

---

### Q: GitLab CI/CD minutes ကုန်သွားရင်?

**A**:
- Shared runner မသုံးနိုင်တော့ပါ
- Self-hosted runner ထည့်သွင်းနိုင်ပါတယ်
- နောက်လမှာ minutes ပြန်ရပါတယ်

---

### Q: Private project ကို ဘယ်သူတွေ ကြည့်နိုင်လဲ?

**A**:
- ကိုယ်တိုင်
- ဖိတ်ကြားထားတဲ့ member များ
- Group owner/maintainer များ

---

## 🔧 CI/CD အကြောင်း

### Q: Pipeline fail ရင် ဘယ်လို debug လုပ်မလဲ?

**A**:
1. Pipeline > Job ကို click
2. Job log ထဲမှာ error message ရှာပါ
3. `echo` command ထည့်ပြီး debug လုပ်ပါ
4. Job log download လုပ်ပြီး ကြည့်ပါ

---

### Q: CI/CD minutes ဘယ်လို ချွေတာမလဲ?

**A**:
- `rules` ဖြင့် လိုအပ်တဲ့အခါမှ run ပါ
- Cache သုံးပါ (dependency download လျှော့ချ)
- Lightweight Docker image သုံးပါ
- `needs` ဖြင့် parallel run လုပ်ပါ

---

### Q: .gitlab-ci.yml syntax error ရှိရင်?

**A**:

GitLab မှာ built-in CI Lint tool ရှိပါတယ်:
1. Project > CI/CD > **CI Lint** (သို့) **Validate**
2. `.gitlab-ci.yml` content paste လုပ်ပါ
3. **Validate** နှိပ်ပါ

---

### Q: Protected branch ဆိုတာ ဘာလဲ?

**A**:
- Direct push ပိတ်ထားတဲ့ branch
- Merge Request ဖြင့်သာ ပြောင်းလဲနိုင်
- `main` branch ကို အမြဲ protect လုပ်ထားသင့်ပါတယ်

---

## 🛠️ ပြဿနာ ဖြေရှင်းခြင်း

### Q: git push လုပ်ရင် "rejected" ပေါ်တယ်

**A**:

```bash
# Remote မှာ ပြောင်းလဲမှု ရှိနေလို့ပါ
git pull --rebase
git push
```

---

### Q: Merge conflict ဖြစ်ရင် ဘယ်လို ဖြေရှင်းမလဲ?

**A**:

1. `git status` ဖြင့် conflict ဖြစ်တဲ့ ဖိုင်တွေ ကြည့်ပါ
2. ဖိုင်ထဲမှာ `<<<<<<<`, `=======`, `>>>>>>>` marker တွေ ဖျက်ပါ
3. လိုချင်တဲ့ ကုဒ် ထားပါ
4. `git add` + `git commit` လုပ်ပါ

---

### Q: မှားယွင်းတဲ့ commit ကို ဘယ်လို ပြန်ပြင်မလဲ?

**A**:

```bash
# နောက်ဆုံး commit message ပြင်ဆင်
git commit --amend

# နောက်ဆုံး commit ဖျက် (changes ထား)
git reset --soft HEAD~1

# နောက်ဆုံး commit ဖျက် (changes ပါ ဖျက်) ⚠️
git reset --hard HEAD~1

# Push လုပ်ပြီးသား commit ပြန်ပြင်
git revert HEAD
git push
```

---

### Q: .gitignore ထဲ ထည့်ပြီးသား ဖိုင်ကို track လုပ်နေတုန်း

**A**:

```bash
# Cache ကနေ ဖျက်ပါ
git rm --cached filename.txt
git commit -m "Remove: filename.txt from tracking"
```

---

### Q: SSH key အလုပ်မလုပ်ဘူး

**A**:

```bash
# SSH agent စစ်ဆေးပါ
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Connection test
ssh -T git@gitlab.com

# မရသေးရင် key အသစ် ပြန်ဖန်တီးပါ
ssh-keygen -t ed25519 -C "your-email@example.com"
```

---

> 💡 **ထပ်မေးလိုတာရှိရင်** — [GitLab Documentation](https://docs.gitlab.com/) မှာ ရှာဖွေနိုင်ပါတယ်။
