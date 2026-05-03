# Project ဖန်တီးခြင်း

## 📌 အကျဉ်းချုပ်

GitLab မှာ project (repository) အသစ် ဖန်တီးပုံကို ရှင်းပြပါမယ်။

---

## 🆕 Project အသစ် ဖန်တီးခြင်း

### အဆင့် ၁ — New Project နှိပ်ပါ

GitLab dashboard မှာ **New project** (သို့) **+** ခလုတ်ကို နှိပ်ပါ။

### အဆင့် ၂ — Project အမျိုးအစား ရွေးပါ

| အမျိုးအစား | ရှင်းလင်းချက် |
|-----------|-------------|
| **Create blank project** | အစအဆုံး ကိုယ်တိုင် ဖန်တီး |
| **Create from template** | Template မှ ဖန်တီး |
| **Import project** | တခြားနေရာမှ ယူဆောင် |

### အဆင့် ၃ — Project အချက်အလက် ဖြည့်ပါ

| အချက်အလက် | ဖြည့်ရန် |
|------------|---------|
| **Project name** | ပရောဂျက် အမည် |
| **Project slug** | URL မှာ သုံးမယ့် အမည် (auto-generated) |
| **Project description** | အကျဉ်းချုပ် (optional) |
| **Visibility** | Private / Internal / Public |
| **Initialize repository** | README ထည့်မလား |

### အဆင့် ၄ — Visibility Level

| Level | ရှင်းလင်းချက် |
|-------|-------------|
| **Private** | ကိုယ်နဲ့ ဖိတ်ကြားထားသူများသာ |
| **Internal** | GitLab instance ရှိ user အားလုံး |
| **Public** | လူတိုင်း ကြည့်ရှုနိုင် |

### အဆင့် ၅ — **Create project** နှိပ်ပါ

---

## 📂 Project အမျိုးအစားများ

### Blank Project

```bash
# Local repository ရှိပြီးသား ဖြစ်ရင်
git remote add origin https://gitlab.com/username/project.git
git push -u origin main
```

### Template မှ ဖန်တီးခြင်း

GitLab က template အမျိုးမျိုး ပေးပါတယ်:
- Node.js Express
- Ruby on Rails
- Spring Boot
- .NET Core
- အခြားများစွာ

### Import လုပ်ခြင်း

တခြားနေရာက project ယူဆောင်နိုင်ပါတယ်:
- GitHub
- Bitbucket
- GitLab.com (self-hosted)
- URL ဖြင့်

---

## ⚙️ Project Settings

### General Settings

Project > Settings > General မှာ:

- **Project name** — ပြန်ပြင်ဆင်နိုင်
- **Description** — ဖြည့်ပါ
- **Topics** — tag များ ထည့်ပါ
- **Visibility** — ပြောင်းနိုင်
- **Default branch** — main (သို့) master

### Repository Settings

Project > Settings > Repository မှာ:

- **Default branch** — ပြောင်းနိုင်
- **Branch rules** — branch protection သတ်မှတ်နိုင်
- **Push rules** — push စည်းမျဉ်းများ

---

## 🗑️ Project ဖျက်ခြင်း

> ⚠️ **သတိ**: ဖျက်ပြီးရင် ပြန်မရနိုင်ပါ။

1. Settings > General > Advanced
2. **Delete project** နှိပ်ပါ
3. အတည်ပြုရန် project အမည် ရိုက်ထည့်ပါ
4. **Confirm** နှိပ်ပါ

---

## 📝 အနှစ်ချုပ်

- **New project** နှိပ်ပြီး project အသစ် ဖန်တီးနိုင်တယ်
- Visibility level (Private/Internal/Public) ရွေးချယ်နိုင်တယ်
- Template မှ ဖန်တီးနိုင်တယ် (သို့) တခြားနေရာမှ import လုပ်နိုင်တယ်
- Project ဖျက်ရင် ပြန်မရနိုင်ပါ

---

**နောက်အခန်း**: [Repository စီမံခြင်း →](./03-repository-management.md)
