# Branch စီမံခြင်း

## 📌 အကျဉ်းချုပ်

**Branch** ဆိုတာ ကုဒ်ရဲ့ မိတ္တူတစ်ခုကို သီးခြား လမ်းကြောင်းခွဲပြီး အလုပ်လုပ်ခြင်း ဖြစ်ပါတယ်။ Feature အသစ်တွေ၊ bug fix တွေကို main code ကို မထိခိုက်စေဘဲ လုပ်ဆောင်နိုင်ပါတယ်။

---

## 🌿 Branch ဆိုတာ ဘာကြောင့် အရေးကြီးလဲ?

### Branch မရှိရင်:

```
main: A ── B ── C ── D ── E ── F
      feature    bugfix   feature
      (ရောနှောနေတယ်, ပြဿနာ ဖြစ်နိုင်တယ်)
```

### Branch ရှိရင်:

```
main:    A ── B ── E ── F
              \       /
feature:       C ── D
```

---

## 📋 Branch အမျိုးအစားများ

### GitLab Flow အကြံပြု Branch များ

| Branch | ရည်ရွယ်ချက် | ဥပမာ |
|--------|------------|-------|
| `main` | ထုတ်လုပ်မှု ကုဒ် | `main` |
| `feature` | Feature အသစ် | `feature/user-login` |
| `bugfix` | Bug ပြင်ခြင်း | `bugfix/login-error` |
| `hotfix` | အရေးပေါ် ပြင်ဆင်ခြင်း | `hotfix/security-patch` |
| `release` | version အသစ် ပြင်ဆင်ခြင်း | `release/v1.0.0` |
| `develop` | ဖွံ့ဖြိုးတိုးတက်မှု branch | `develop` |

---

## 🔧 Branch အမိန့်ပေးများ

### Branch အသစ် ဖန်တီးခြင်း

```bash
# branch အသစ် ဖန်တီးပြီး switch လုပ်ခြင်း (အကြံပြု)
git checkout -b feature/user-login

# ဒါမှမဟုတ် Git 2.23+ ဖြစ်ရင်
git switch -c feature/user-login

# branch အသစ် ဖန်တီးရုံ (switch မလုပ်)
git branch feature/user-login
```

### Branch များ ကြည့်ရှုခြင်း

```bash
# local branch များ
git branch

# remote branch များ အပါအဝင်
git branch -a

# နောက်ဆုံး commit ပါ ပြရန်
git branch -v

# merged branch များ
git branch --merged
```

### Branch ပြောင်းခြင်း

```bash
# checkout ဖြင့်
git checkout feature/user-login

# switch ဖြင့် (Git 2.23+)
git switch feature/user-login
```

### Branch ဖျက်ခြင်း

```bash
# merged ဖြစ်ပြီးသား branch ဖျက်ရန်
git branch -d feature/user-login

# မဖျက်ရသေးတဲ့ branch ဖျက်ရန် (⚠️ သတိထားပါ)
git branch -D feature/user-login

# remote branch ဖျက်ရန်
git push origin --delete feature/user-login
```

---

## 🏗️ Branch Naming Convention

ကောင်းတဲ့ branch အမည် ပုံစံ:

```
type/short-description

ဥပမာ:
feature/user-authentication
bugfix/login-button-error
hotfix/security-xss-patch
release/v2.0.0
docs/update-readme
refactor/database-connection
test/add-unit-tests
```

### Branch အမည် စည်းမျဉ်းများ

- ✅ lowercase သုံးပါ
- ✅ စကားလုံးခြားရန် `-` (hyphen) သုံးပါ
- ✅ တိုတိုနဲ့ ရှင်းရှင်း ရေးပါ
- ❌ space မသုံးပါနဲ့
- ❌ ရှည်လွန်းတဲ့ အမည် မပေးပါနဲ့

---

## 🔄 Branch Workflow ဥပမာ

### Feature Branch Workflow

```bash
# 1. main branch ပေါ် ပြန်သွားပါ
git checkout main
git pull

# 2. feature branch အသစ် ဖန်တီးပါ
git checkout -b feature/add-search

# 3. ကုဒ် ရေးပါ
# ... ဖိုင်တွေ ပြင်ဆင် ...

# 4. commit လုပ်ပါ
git add .
git commit -m "Add search functionality"

# 5. remote ထဲ push လုပ်ပါ
git push -u origin feature/add-search

# 6. GitLab မှာ Merge Request ဖန်တီးပါ
# 7. Code Review ပြီးရင် merge လုပ်ပါ
```

---

## 📝 အနှစ်ချုပ်

- Branch က main code ကို မထိခိုက်စေဘဲ feature ရေးနိုင်တယ်
- `git checkout -b` နဲ့ branch အသစ် ဖန်တီးပြီး switch လုပ်နိုင်တယ်
- Branch အမည်ကို `type/description` ပုံစံ သုံးသင့်တယ်
- Feature ပြီးရင် merge ပြီး branch ကို ဖျက်သင့်တယ်

---

**နောက်အခန်း**: [Merge လုပ်ခြင်း →](./02-merging.md)
