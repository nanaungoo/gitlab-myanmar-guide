# Merge လုပ်ခြင်း

## 📌 အကျဉ်းချုပ်

**Merge** ဆိုတာ branch နှစ်ခု (သို့) နှစ်ခုထက်ပိုတဲ့ branch တွေကို ပေါင်းခြင်း ဖြစ်ပါတယ်။ Feature branch က ပြီးသွားရင် main branch ထဲ ပေါင်းထည့်ပါတယ်။

---

## 🔀 Merge နည်းလမ်း ၃ မျိုး

### 1. Fast-forward Merge

Branch ခွဲပြီးနောက် main branch မှာ commit အသစ် မရှိခဲ့ရင်:

```
Before:
main:    A ── B
              \
feature:        C ── D

After (fast-forward):
main:    A ── B ── C ── D
```

```bash
git checkout main
git merge feature/user-login
# "Fast-forward" ဆိုတဲ့ စာသား ပေါ်လာပါလိမ့်မယ်
```

### 2. Three-way Merge (No Fast-forward)

Main branch မှာလည်း commit ရှိနေခဲ့ရင်:

```
Before:
main:    A ── B ── E
              \
feature:        C ── D

After:
main:    A ── B ── E ── F (merge commit)
              \       /
feature:        C ── D
```

```bash
git checkout main
git merge feature/user-login
# merge commit အသစ် ဖန်တီးပေးပါတယ်
```

### 3. Squash Merge

Feature branch ရဲ့ commit အားလုံးကို commit တစ်ခုတည်းအဖြစ် ပေါင်းပါတယ်။

```bash
git checkout main
git merge --squash feature/user-login
git commit -m "Add user login feature"
```

---

## 🆚 Merge နည်းလမ်း နှိုင်းယှဉ်ခြင်း

| နည်းလမ်း | ကောင်းတဲ့အချက် | ဆိုးတဲ့အချက် |
|----------|------------|-----------|
| **Fast-forward** | History သပ်ရပ်တယ် | Merge commit မရှိ |
| **Three-way** | History အပြည့်အစုံ | Branch ရှုပ်ထွေးနိုင် |
| **Squash** | History သပ်ရပ်တယ် | Commit history ဆုံးရှုံး |

---

## 🔧 Merge အမိန့်ပေးများ

### အခြေခံ Merge

```bash
# branch ပြောင်းပြီး merge
git checkout main
git merge feature/user-login

# commit message သတ်မှတ်ပြီး merge
git merge feature/user-login -m "Merge user login feature"
```

### Merge ပြီးနောက် branch ဖျက်ခြင်း

```bash
# merge ပြီးရင် feature branch ဖျက်ပါ
git branch -d feature/user-login

# remote branch ပါ ဖျက်ရန်
git push origin --delete feature/user-login
```

### Merge ဖျက်သိမ်းခြင်း (Undo)

```bash
# နောက်ဆုံး merge ကို ပြန်ဖျက်ရန်
git revert -m 1 <merge-commit-hash>

# ဥပမာ
git revert -m 1 abc1234
```

---

## ⚔️ Conflict ဖြစ်ခြင်း

Merge လုပ်တဲ့အခါ ဖိုင်တူညီတဲ့ နေရာတွေမှာ ပြောင်းလဲမှု ကွဲပြားနေရင် conflict ဖြစ်ပါတယ်။

### Conflict ပုံစံ:

```
<<<<<<< HEAD
main branch ထဲက ကုဒ်
=======
feature branch ထဲက ကုဒ်
>>>>>>> feature/user-login
```

### Conflict ဖြေရှင်းခြင်း:

```bash
# 1. conflict ဖြစ်တဲ့ ဖိုင်တွေ ကြည့်ရန်
git status

# 2. ဖိုင်တွေ ပြင်ဆင်ပါ (editor ဖြင့်)
# <<<<<<< နှင့် >>>>>>> ကြားက ကုဒ်ကို ပြင်ဆင်ပါ

# 3. ပြင်ဆင်ပြီးသား ဖိုင်တွေ add လုပ်ပါ
git add resolved-file.txt

# 4. merge ဆက်လက် ပြီးမြောက်ပါ
git commit
```

> Conflict အကြောင်း အသေးစိတ်ကို [Conflict ဖြေရှင်းခြင်း](./05-conflicts.md) မှာ ဖတ်ပါ။

---

## 📝 အနှစ်ချုပ်

- Merge က branch တွေကို ပေါင်းပေးတယ်
- Fast-forward, Three-way, Squash — နည်းလမ်း ၃ မျိုး ရှိတယ်
- Conflict ဖြစ်ရင် ဖိုင်ထဲမှာ ပြင်ဆင်ပြီး `git add` + `git commit` လုပ်ရတယ်
- Merge ပြီးရင် feature branch ကို ဖျက်သင့်တယ်

---

**နောက်အခန်း**: [Rebase လုပ်ခြင်း →](./03-rebasing.md)
