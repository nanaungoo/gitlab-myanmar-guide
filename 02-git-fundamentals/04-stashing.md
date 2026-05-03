# Stash လုပ်ခြင်း

## 📌 အကျဉ်းချုပ်

**Stash** ဆိုတာ လက်ရှိ ပြင်ဆင်နေတဲ့ ကုဒ်တွေကို ယာယီ သိမ်းဆည်းထားခြင်း ဖြစ်ပါတယ်။ Branch ပြောင်းရတဲ့အခါ commit မလုပ်ရသေးတဲ့ ကုဒ်တွေကို ယာယီ သိမ်းထားနိုင်ပါတယ်။

---

## 🎯 ဘယ်အခါ သုံးမလဲ?

- ကုဒ်ရေးနေရင်း urgent bug fix လုပ်ရတဲ့အခါ
- Branch ပြောင်းရတဲ့အခါ commit မလုပ်ချင်သေးရင်
- ကိုယ့်ကုဒ်ကို ယာယီ သန့်ရှင်းအောင် လုပ်ချင်ရင်

---

## 🔧 Stash အမိန့်ပေးများ

### Stash လုပ်ခြင်း

```bash
# အခြေခံ stash
git stash

# message ထည့်ပြီး stash
git stash push -m "Work in progress: login feature"

# ဖိုင်တစ်ခုတည်း stash
git stash push -m "partial stash" -- filename.txt

# untracked (git add မလုပ်ရသေးတဲ့) ဖိုင်များပါ stash
git stash -u
```

### Stash များ ကြည့်ရှုခြင်း

```bash
# stash list ကြည့်ရန်
git stash list

# ရလဒ်:
# stash@{0}: WIP on feature: abc1234 Login page
# stash@{1}: WIP on main: def5678 Initial setup
```

### Stash ပြန်ယူခြင်း

```bash
# နောက်ဆုံး stash ပြန်ယူပြီး stash list ထဲက ဖျက်ပါ
git stash pop

# နောက်ဆုံး stash ပြန်ယူပေမယ့် list ထဲ ထားပါ
git stash apply

# တိကျတဲ့ stash ပြန်ယူရန်
git stash pop stash@{2}
```

### Stash ဖျက်ခြင်း

```bash
# နောက်ဆုံး stash ဖျက်ရန်
git stash drop

# တိကျတဲ့ stash ဖျက်ရန်
git stash drop stash@{1}

# stash အားလုံး ဖျက်ရန်
git stash clear
```

### Stash ထဲက ဖိုင်တွေ ကြည့်ရှုခြင်း

```bash
# stash ထဲက ပြောင်းလဲမှု ကြည့်ရန်
git stash show

# အသေးစိတ် ကြည့်ရန်
git stash show -p

# တိကျတဲ့ stash
git stash show -p stash@{1}
```

---

## 📝 Stash Workflow ဥပမာ

```bash
# 1. ကုဒ်ရေးနေတယ်
echo "work in progress" >> app.js

# 2. urgent bug fix လုပ်ရမယ်
git stash push -m "WIP: app.js changes"

# 3. bugfix branch ပြောင်းပြီး fix လုပ်ပါ
git checkout hotfix/critical-bug
# ... fix လုပ်ပြီး commit + push ...

# 4. feature branch ပြန်ပြောင်းပါ
git checkout feature/my-work

# 5. stash ပြန်ယူပါ
git stash pop

# 6. ဆက်လက် အလုပ်လုပ်ပါ
```

---

## 📝 အနှစ်ချုပ်

- Stash က commit မလုပ်ရသေးတဲ့ ကုဒ်တွေကို ယာယီ သိမ်းပေးတယ်
- `git stash push -m "message"` နဲ့ message ထည့်ပြီး သိမ်းနိုင်တယ်
- `git stash pop` နဲ့ ပြန်ယူနိုင်တယ်
- `git stash list` နဲ့ stash များ ကြည့်နိုင်တယ်

---

**နောက်အခန်း**: [Conflict ဖြေရှင်းခြင်း →](./05-conflicts.md)
