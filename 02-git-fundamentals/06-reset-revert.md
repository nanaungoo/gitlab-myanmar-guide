# Git Reset နှင့် Revert

## 📌 အကျဉ်းချုပ်

**Reset** နှင့် **Revert** ဆိုတာ ပြောင်းလဲမှုတွေကို ပြန်ပြင်ဆင်ရန် သုံးတဲ့ command များ ဖြစ်ပါတယ်။ ဒါပေမယ့် လုပ်ဆောင်ပုံ ကွဲပြားပါတယ်။

---

## 🔄 Reset vs Revert

| အင်္ဂါရပ် | Reset | Revert |
|----------|-------|--------|
| **လုပ်ဆောင်ချက်** | Commit တွေ ဖျက်ပါတယ် | Commit အသစ်ဖြင့် ပြန်ပြင်ပါတယ် |
| **History** | ပြောင်းလဲသွားတယ် | မပြောင်းလဲပါ |
| **Shared branch** | ❌ မသုံးသင့် | ✅ သုံးနိုင်တယ် |
| **သုံးရတာ** | ပိုခက် | ပိုလွယ် |

---

## 🔙 git reset

### Reset Modes

| Mode | Working Dir | Staging | History |
|------|------------|---------|---------|
| `--soft` | မပြောင်း | မပြောင်း | ပြန်သွား |
| `--mixed` (default) | မပြောင်း | ပြန်သွား | ပြန်သွား |
| `--hard` | ပြန်သွား | ပြန်သွား | ပြန်သွား |

### အသုံးပြုပုံ

```bash
# နောက်ဆုံး commit ပြန်ဖျက်ရန် (changes ထားပါ)
git reset --soft HEAD~1

# နောက်ဆုံး commit ပြန်ဖျက်ရန် (staging ပြန်ဖျက်)
git reset HEAD~1
git reset --mixed HEAD~1

# နောက်ဆုံး commit ပြန်ဖျက်ရန် (changes အားလုံး ပြန်ဖျက်) ⚠️
git reset --hard HEAD~1

# တိကျတဲ့ commit ထိ ပြန်သွားရန်
git reset --hard abc1234

# ဖိုင်တစ်ဖိုင်တည်း unstaging
git reset filename.txt
```

### ဥပမာ — Soft Reset

```bash
# commit 3 ခု လုပ်ပြီးမှ message ပြင်ဆင်ချင်ရင်
git reset --soft HEAD~1
git commit -m "ပြင်ဆင်ထားတဲ့ message အသစ်"
```

---

## ↩️ git revert

Revert က commit အသစ် ဖန်တီးပြီး ပြောင်းလဲမှုကို ပြန်ပြင်ပေးပါတယ်။

```bash
# နောက်ဆုံး commit ပြန်ပြင်ရန်
git revert HEAD

# တိကျတဲ့ commit ပြန်ပြင်ရန်
git revert abc1234

# commit message မပြင်ဘဲ revert
git revert --no-edit HEAD

# revert ပယ်ဖျက်ရန် (revert ရဲ့ revert)
git revert HEAD~1
```

### Revert Workflow

```bash
# 1. ပြန်ပြင်ဆင်ချင်တဲ့ commit ရှာပါ
git log --oneline

# 2. revert လုပ်ပါ
git revert abc1234

# 3. editor မှာ commit message ကြည့်ပြီး သိမ်းပါ
# 4. push လုပ်ပါ
git push
```

---

## 🚨 သတိပြုရန်

### Push လုပ်ပြီးသား commit — reset မလုပ်ပါနဲ့

```bash
# ❌ ဒီလို မလုပ်ပါနဲ့ (shared branch မှာ)
git reset --hard HEAD~3
git push --force

# ✅ ဒီလို လုပ်ပါ
git revert HEAD
git push
```

### reflog — ပြန်ကယ်နိုင်တယ်

```bash
# reset လုပ်ပြီးမှ ပြန်လိုချင်ရင်
git reflog
# ယခင် commit hash ကို ရှာပါ
git reset --hard HEAD@{1}
```

---

## 📝 အနှစ်ချုပ်

- **Reset**: commit history ကို ပြန်ပြင်ဆင်တယ် (local အတွက်)
- **Revert**: commit အသစ်ဖြင့် ပြောင်းလဲမှုကို ပြန်ပြင်တယ် (shared branch အတွက်)
- Push လုပ်ပြီးသား commit ကို reset မလုပ်သင့်ပါ
- `git reflog` ဖြင့် ဆုံးရှုံးသွားတဲ့ commit တွေ ပြန်ရှာနိုင်တယ်

---

**နောက်အခန်း**: [GitLab အကောင့် ဖွင့်ခြင်း →](../03-gitlab-basics/01-account-setup.md)
