# Conflict ဖြေရှင်းခြင်း

## 📌 အကျဉ်းချုပ်

**Conflict** ဆိုတာ merge သို့မဟုတ် rebase လုပ်တဲ့အခါ ဖိုင်တစ်ခုတည်းရဲ့ တူညီတဲ့နေရာမှာ ကွဲပြားတဲ့ ပြောင်းလဲမှုတွေ ရှိနေခြင်း ဖြစ်ပါတယ်။

---

## 🔍 Conflict ဘယ်အခါ ဖြစ်လဲ?

- **Merge**: ဖိုင်တူညီတဲ့ နေရာမှာ နှစ်ဖက်စလုံး ပြင်ဆင်ထားရင်
- **Rebase**: base branch နဲ့ feature branch မှာ ဖိုင်တူညီတဲ့ နေရာ ပြင်ဆင်ထားရင်
- **Pull**: remote က ပြောင်းလဲမှုနဲ့ local ပြောင်းလဲမှု တိုက်မိရင်

---

## 📖 Conflict ပုံစံ

Git က conflict ဖြစ်တဲ့ ဖိုင်ထဲမှာ marker တွေ ထည့်ပေးပါတယ်:

```
<<<<<<< HEAD
ဒါက main branch ထဲက ကုဒ်
console.log("Hello from main");
=======
ဒါက feature branch ထဲက ကုဒ်
console.log("Hello from feature");
>>>>>>> feature/my-branch
```

| Marker | အဓိပ္ပာယ် |
|--------|----------|
| `<<<<<<< HEAD` | လက်ရှိ branch ရဲ့ ကုဒ် စတင် |
| `=======` | ကွဲပြားမှု ခြားနား |
| `>>>>>>> branch` | တခြား branch ရဲ့ ကုဒ် ဆုံး |

---

## 🔧 Conflict ဖြေရှင်းခြင်း — အဆင့်ဆင့်

### အဆင့် ၁ — Conflict ဖြစ်တဲ့ ဖိုင်တွေ ကြည့်ပါ

```bash
git status
```

```
Unmerged paths:
  both modified:   app.js
  both modified:   styles.css
```

### အဆင့် ၂ — ဖိုင်တွေ ပြင်ဆင်ပါ

Editor ဖြင့် ဖိုင်ကို ဖွင့်ပြီး conflict marker တွေ ဖျက်ပါ။ လိုချင်တဲ့ ကုဒ်ကို ထားပါ:

**ရွေးချယ်စရာ ၃ ခု:**

```javascript
// 1. HEAD (လက်ရှိ branch) ကို ထားချင်ရင်
console.log("Hello from main");

// 2. Feature branch ကို ထားချင်ရင်
console.log("Hello from feature");

// 3. နှစ်ခုစလုံး ထားချင်ရင်
console.log("Hello from main");
console.log("Hello from feature");
```

### အဆင့် ၃ — ပြင်ဆင်ပြီးသား ဖိုင် add လုပ်ပါ

```bash
git add app.js
git add styles.css
```

### အဆင့် ၄ — Merge ဆက်လက် ပြီးမြောက်ပါ

```bash
# merge conflict ဖြစ်ရင်
git commit

# rebase conflict ဖြစ်ရင်
git rebase --continue
```

---

## 🛠️ Conflict Resolution Tools

### CLI Tools

```bash
# merge tool ဖွင့်ရန်
git mergetool
```

### Popular Merge Tools

| Tool | OS | အခမဲ့ |
|------|-----|-------|
| VS Code | All | ✅ |
| vimdiff | All | ✅ |
| meld | Linux | ✅ |
| Beyond Compare | All | ❌ |
| KDiff3 | All | ✅ |

### VS Code ဖြင့် Conflict ဖြေရှင်းခြင်း

VS Code က conflict ဖြစ်တဲ့အခါ အပေါ်မှာ button တွေ ပြပေးပါတယ်:

- **Accept Current Change** — HEAD ကုဒ်ကို ထားပါ
- **Accept Incoming Change** — ပြင်ဆင်ထားတဲ့ ကုဒ်ကို ထားပါ
- **Accept Both Changes** — နှစ်ခုစလုံး ထားပါ
- **Compare Changes** — ကွဲပြားမှု ကြည့်ပါ

---

## ❌ Conflict ဖြေရှင်းမှု ပယ်ဖျက်ခြင်း

```bash
# merge ဖျက်သိမ်းပြီး ယခင်အခြေအနေ ပြန်သွားရန်
git merge --abort

# rebase ဖျက်သိမ်းပြီး ယခင်အခြေအနေ ပြန်သွားရန်
git rebase --abort
```

---

## 🛡️ Conflict ကာကွယ်ခြင်း

### 1. မကြာခဏ pull လုပ်ပါ

```bash
# နေ့စဉ် main branch က ပြောင်းလဲမှုတွေ ယူပါ
git checkout main
git pull
git checkout feature/my-branch
git merge main  # သို့မဟုတ် git rebase main
```

### 2. သေးငယ်တဲ့ commit လုပ်ပါ

- Commit ကြီးကြီးတွေ လုပ်တာထက် သေးသေးလေးတွေ ခွဲလုပ်ပါ

### 3. Communication

- အဖွဲ့ထဲမှာ ဘယ်ဖိုင်တွေ ပြင်ဆင်နေလဲ ပြောပြပါ

---

## 📝 အနှစ်ချုပ်

- Conflict က ဖိုင်တူညီတဲ့ နေရာမှာ ကွဲပြားတဲ့ ပြောင်းလဲမှု ရှိတဲ့အခါ ဖြစ်တယ်
- `<<<<<<<`, `=======`, `>>>>>>>` marker တွေကို ဖျက်ပြီး လိုချင်တဲ့ ကုဒ် ထားပါ
- ပြင်ဆင်ပြီးရင် `git add` + `git commit` လုပ်ပါ
- `git merge --abort` / `git rebase --abort` နဲ့ ပယ်ဖျက်နိုင်တယ်
- မကြာခဏ pull/merge လုပ်ခြင်းဖြင့် conflict ကို လျှော့ချနိုင်တယ်

---

**နောက်အခန်း**: [Git Reset နှင့် Revert →](./06-reset-revert.md)
