# Rebase လုပ်ခြင်း

## 📌 အကျဉ်းချုပ်

**Rebase** ဆိုတာ branch ရဲ့ base point ကို ပြောင်းလဲခြင်း ဖြစ်ပါတယ်။ Merge လိုပဲ branch ပေါင်းပေမယ့် history ကို ပိုပြီး သပ်ရပ်စေပါတယ်။

---

## 🔄 Rebase vs Merge

### Merge:

```
main:    A ── B ── E ── F (merge commit)
              \       /
feature:        C ── D
```

### Rebase:

```
main:    A ── B ── E ── C' ── D'
                              (rebased commits)
```

Rebase က commit အသစ်တွေ ဖန်တီးပြီး history ကို linear ဖြစ်အောင် လုပ်ပေးပါတယ်။

---

## 🔧 Rebase အမိန့်ပေးများ

### အခြေခံ Rebase

```bash
# feature branch ပေါ်မှာ ရှိနေစဉ်
git checkout feature/user-login

# main branch ပေါ် rebase
git rebase main
```

### Interactive Rebase

Commit တွေကို ပြန်ပြင်ဆင်ခြင်း:

```bash
# နောက်ဆုံး 3 commits ပြန်ပြင်ဆင်ရန်
git rebase -i HEAD~3
```

Editor ထဲမှာ:

```
pick abc1234 First commit
pick def5678 Second commit
pick ghi9012 Third commit
```

**Command များ:**

| Command | လုပ်ဆောင်ချက် |
|---------|-------------|
| `pick` | commit ကို အတိုင်း ထားပါ |
| `reword` | commit message ပြန်ပြင်ပါ |
| `edit` | commit ကို ပြင်ဆင်ပါ |
| `squash` | ယခင် commit ထဲ ပေါင်းထည့်ပါ |
| `fixup` | squash လိုပဲ message ကို ပယ်ဖျက်ပါ |
| `drop` | commit ကို ဖျက်ပါ |

### ဥပမာ — Squash

```
pick abc1234 Add login page
squash def5678 Fix login page styling
squash ghi9012 Add login validation
```

ရလဒ်: commit ၃ ခု → commit ၁ ခု

---

## ⚠️ Rebase စည်းမျဉ်း

> **ပုံမှန်အားဖြင့်: Push လုပ်ပြီးသား commit တွေကို rebase မလုပ်ပါနဲ့။**

```bash
# ❌ ဒီလို မလုပ်ပါနဲ့
git checkout main
git rebase feature  # main branch ပေါ်မှာ ရှိနေစဉ် rebase

# ✅ ဒီလို လုပ်ပါ
git checkout feature
git rebase main  # feature branch ပေါ်မှာ ရှိနေစဉ် rebase
```

**ဘာကြောင့်လဲ?**
Rebase က commit hash တွေ ပြောင်းသွားပါတယ်။ တခြားသူတွေနဲ့ shared branch မှာ ပြဿနာ ဖြစ်နိုင်ပါတယ်။

---

## 🔄 Rebase Workflow

```bash
# 1. main branch အသစ်တွေ ယူပါ
git fetch origin

# 2. feature branch ပေါ် ပြန်သွားပါ
git checkout feature/user-login

# 3. main ပေါ် rebase လုပ်ပါ
git rebase origin/main

# 4. conflict ရှိရင် ဖြေရှင်းပြီး:
git add resolved-file.txt
git rebase --continue

# 5. rebase ပြီးရင် force push (⚠️ သတိထားပါ)
git push --force-with-lease
```

---

## 🆚 Merge vs Rebase — ဘယ်အခါ သုံးမလဲ?

| အခြေအနေ | Merge | Rebase |
|---------|-------|--------|
| Shared branch | ✅ | ❌ |
| Local feature branch | ✅ | ✅ |
| History သပ်ရပ်စေချင်ရင် | ❌ | ✅ |
| Merge commit လိုချင်ရင် | ✅ | ❌ |
| အစပိုင်း လေ့လာသူ | ✅ ပိုလွယ် | ⚠️ ပိုခက် |

---

## 📝 အနှစ်ချုပ်

- Rebase က history ကို linear ဖြစ်အောင် လုပ်ပေးတယ်
- Interactive rebase နဲ့ commit တွေကို ပြန်ပြင်ဆင်နိုင်တယ်
- Push လုပ်ပြီးသား commit တွေကို rebase မလုပ်သင့်ပါ
- `--force-with-lease` က `--force` ထက် ပိုလုံခြုံပါတယ်

---

**နောက်အခန်း**: [Stash လုပ်ခြင်း →](./04-stashing.md)
