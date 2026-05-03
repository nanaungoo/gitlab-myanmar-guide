# Repository စီမံခြင်း

## 📌 အကျဉ်းချုပ်

GitLab repository ထဲမှာ ဖိုင်တွေ ဖန်တီးခြင်း၊ ပြင်ဆင်ခြင်း၊ စီမံခြင်း အကြောင်း လေ့လာကြပါစို့။

---

## 📁 GitLab မှာ ဖိုင်များ စီမံခြင်း

### ဖိုင်အသစ် ဖန်တီးခြင်း

1. Project > Repository > Files
2. **+** ခလုတ် > **New file** နှိပ်ပါ
3. ဖိုင်အမည် ရိုက်ထည့်ပါ (ဥပမာ `app.js`)
4. ကုဒ် ရေးပါ
5. Commit message ထည့်ပါ
6. **Commit changes** နှိပ်ပါ

### ဖိုင် ပြင်ဆင်ခြင်း

1. ပြင်ဆင်လိုတဲ့ ဖိုင်ကို click လုပ်ပါ
2. **Edit** ခလုတ် နှိပ်ပါ
3. ပြင်ဆင်ပါ
4. **Commit changes** နှိပ်ပါ

### ဖိုင် ဖျက်ခြင်း

1. ဖျက်လိုတဲ့ ဖိုင်ကို click လုပ်ပါ
2. ဖိုင်ထဲ ဝင်ပြီး **Delete** ခလုတ် နှိပ်ပါ
3. Commit message ထည့်ပါ
4. **Delete file** နှိပ်ပါ

### ဖိုလ်ဒါ ဖန်တီးခြင်း

GitLab မှာ တိုက်ရိုက် ဖိုလ်ဒါ ဖန်တီးလို့ မရပါ။ ဖိုင်ဖန်တီးတဲ့အခါ path ထဲ ထည့်ပေးပါ:

```
# ဖိုလ်ဒါအတွင်း ဖိုင် ဖန်တီးရန်
src/components/App.js
```

`/` ပါတဲ့ ဖိုင်အမည် ရိုက်ထည့်ရင် ဖိုလ်ဒါ အလိုအလျောက် ဖန်တီးပေးပါတယ်။

---

## 📤 Local မှ Push လုပ်ခြင်း

```bash
# 1. Local repository ရှိပြီးသား ဖြစ်ရင်
cd my-project

# 2. Remote ထည့်ပါ
git remote add origin https://gitlab.com/username/project.git

# 3. Push လုပ်ပါ
git push -u origin main
```

### အမျိုးမျိုးသော Protocol များ

| Protocol | URL Format |
|----------|-----------|
| HTTPS | `https://gitlab.com/username/project.git` |
| SSH | `git@gitlab.com:username/project.git` |

---

## 🌿 Branch စီမံခြင်း

### GitLab UI မှာ Branch ဖန်တီးခြင်း

1. Project > Repository > Branches
2. **New branch** နှိပ်ပါ
3. Branch အမည် ထည့်ပါ
4. ဘယ် branch (သို့) commit ကနေ ခွဲမလဲ ရွေးပါ
5. **Create branch** နှိပ်ပါ

### Default Branch ပြောင်းခြင်း

1. Settings > Repository > Branch defaults
2. **Default branch** dropdown မှ ရွေးပါ
3. **Save changes** နှိပ်ပါ

### Branch ကာကွယ်ခြင်း (Protected Branches)

1. Settings > Repository > Protected branches
2. Branch အမည် ရွေးပါ (ဥပမာ `main`)
3. **Allowed to merge** — ဘယ်သူတွေ merge လုပ်နိုင်မလဲ
4. **Allowed to push** — ဘယ်သူတွေ push လုပ်နိုင်မလဲ
5. **Protect** နှိပ်ပါ

> **အကြံပြုချက်**: `main` branch ကို အမြဲ protect လုပ်ထားပါ။

---

## 🏷️ Tag ဖန်တီးခြင်း

Version release အတွက် tag သုံးပါတယ်။

### GitLab UI မှာ

1. Project > Repository > Tags
2. **New tag** နှိပ်ပါ
3. Tag name: `v1.0.0`
4. ဘယ် commit ကနေ ဖန်တီးမလဲ ရွေးပါ
5. **Create tag** နှိပ်ပါ

### CLI မှာ

```bash
# Tag ဖန်တီးပြီး push
git tag v1.0.0
git push origin v1.0.0

# Annotation tag
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0
```

---

## 🔍 Repository ရှာဖွေခြင်း

### ဖိုင် ရှာဖွေခြင်း

1. Project > Repository > Files
2. ဘယ်ညာ ထိပ်က ရှာဖွေရေး icon နှိပ်ပါ
3. ဖိုင်အမည် ရိုက်ထည့်ပါ

### GitLab Global Search

Dashboard ထိပ်က search bar မှာ:
- ပရောဂျက် အမည်
- ကုဒ် အကြောင်းအရာ
- Issue / MR အမှတ်

---

## 📝 အနှစ်ချုပ်

- GitLab UI မှာ ဖိုင်တွေ ဖန်တီး/ပြင်ဆင်/ဖျက် နိုင်တယ်
- `git remote add origin` နဲ့ local repo ကို GitLab နဲ့ ချိတ်ဆက်နိုင်တယ်
- Protected branches ဖြင့် main branch ကို ကာကွယ်နိုင်တယ်
- Tag တွေဖြင့် version release မှတ်တမ်းတင်နိုင်တယ်

---

**နောက်အခန်း**: [GitLab Web IDE →](./04-web-ide.md)
