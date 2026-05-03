# လေ့ကျင့်ခန်း ၁ — Basic Workflow

## 📌 ရည်ရွယ်ချက်

Git + GitLab basic workflow ကို လက်တွေ့ လေ့ကျင့်ပါမယ်။

---

## 🎯 လေ့ကျင့်ခန်း အနှစ်ချုပ်

| အချက်အလက် | ဖော်ပြချက် |
|-----------|-----------|
| **အချိန်** | ၂၀ မိနစ် |
| **အဆင့်** | အခြေခံ |
| **လိုအပ်ချက်** | Git install + GitLab account |

---

## 📝 အဆင့်ဆင့် လေ့ကျင့်ခြင်း

### အဆင့် ၁ — GitLab မှာ Project ဖန်တီးပါ

1. GitLab.com ထဲ ဝင်ပါ
2. **New project** > **Create blank project**
3. Project name: `my-first-project`
4. Visibility: **Public**
5. ✅ Initialize repository with a README
6. **Create project** နှိပ်ပါ

### အဆင့် ၂ — Clone လုပ်ပါ

```bash
# Terminal ဖွင့်ပြီး clone
git clone https://gitlab.com/YOUR_USERNAME/my-first-project.git
cd my-first-project
```

### အဆင့် ၃ — ဖိုင်အသစ် ဖန်တီးပါ

```bash
# app.js ဖိုင် ဖန်တီး
echo 'console.log("Hello GitLab!");' > app.js

# .gitignore ဖိုင် ဖန်တီး
cat > .gitignore << 'EOF'
node_modules/
.env
*.log
EOF
```

### အဆင့် ၄ — Status စစ်ဆေးပါ

```bash
git status
```

```
Untracked files:
  .gitignore
  app.js
```

### အဆင့် ၅ — Add နှင့် Commit

```bash
# Staging area ထဲ ထည့်ပါ
git add .

# မှတ်တမ်းတင်ပါ
git commit -m "Add: initial app.js and .gitignore"
```

### အဆင့် ၆ — Push

```bash
git push origin main
```

### အဆင့် ၇ — GitLab မှာ ကြည့်ပါ

Browser မှာ project page ပြန်ဖွင့်ပြီး ဖိုင်အသစ်တွေ ပေါ်မပေါ် စစ်ဆေးပါ။

---

## 🔄 နောက်ထပ် လေ့ကျင့်ခန်း

### ပြင်ဆင်ပြီး Push

```bash
# app.js ပြင်ဆင်ပါ
echo 'console.log("Hello GitLab! Updated!");' > app.js

# Add + Commit + Push
git add app.js
git commit -m "Update: app.js message"
git push
```

### .gitignore စမ်းကြည့်ပါ

```bash
# .env ဖိုင် ဖန်တီးပါ
echo "SECRET=abc123" > .env

# Status စစ်ဆေးပါ — .env ပေါ်မပေါ် ကြည့်ပါ
git status
# .env မပေါ်ပါ (gitignore ထဲ ပါလို့)
```

---

## ✅ ပြီးမြောက်မှု စစ်ဆေးရန်

- [ ] GitLab မှာ project ဖန်တီးပြီးပြီ
- [ ] Local ထဲ clone လုပ်ပြီးပြီ
- [ ] ဖိုင်အသစ် ဖန်တီးပြီးပြီ
- [ ] add → commit → push workflow လေ့ကျင့်ပြီးပြီ
- [ ] .gitignore အလုပ်လုပ်ပုံ နားလည်ပြီ

---

## 💡 အကြံပြုချက်များ

- Commit message ကို အမြဲ ရှင်းရှင်း ရေးပါ
- တစ်ခါတည်း commit ကြီး မလုပ်ဘဲ အသေးအဖွဲ ခွဲလုပ်ပါ
- `git status` ကို မကြာခဏ သုံးပါ

---

**နောက် လေ့ကျင့်ခန်း**: [လေ့ကျင့်ခန်း ၂ — Team Collaboration →](./02-team-collaboration.md)
