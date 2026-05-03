# GitLab ဆိုတာ ဘာလဲ?

## 📌 အကျဉ်းချုပ်

**GitLab** ဆိုတာ Git repository hosting နှင့် DevOps platform တစ်ခု ဖြစ်ပါတယ်။ Git ရဲ့ စွမ်းဆောင်ရည်ကို အခြေခံပြီး ပရောဂျက် စီမံခြင်း၊ CI/CD၊ code review အစရှိသည်တို့ကို တစ်နေရာတည်းမှာ လုပ်ဆောင်နိုင်ပါတယ်။

---

## 🔍 GitLab vs GitHub vs Bitbucket

| အင်္ဂါရပ် | GitLab | GitHub | Bitbucket |
|----------|--------|--------|-----------|
| **Free CI/CD** | ✅ ပါဝင် | ⚠️ ကန့်သတ် | ⚠️ ကန့်သတ် |
| **Self-hosted** | ✅ ရတယ် | ✅ Enterprise | ✅ Data Center |
| **Free Private Repo** | ✅ အကန့်အသတ်မရှိ | ✅ အကန့်အသတ်မရှိ | ✅ 5 user အထိ |
| **DevOps Platform** | ✅ ပြည့်စုံ | ⚠️ တစ်စိတ်တစ်ပိုင်း | ⚠️ တစ်စိတ်တစ်ပိုင်း |
| **Built-in Registry** | ✅ Container/Package | ❌ | ❌ |
| **Open Source** | ✅ Community Edition | ❌ | ❌ |

---

## ⭐ GitLab ရဲ့ အဓိက စွမ်းဆောင်ရည်များ

### 1. Source Code Management
- Git repository hosting
- Branch management
- Code browsing

### 2. CI/CD (Continuous Integration / Continuous Deployment)
- `.gitlab-ci.yml` ဖြင့် pipeline ဖန်တီးခြင်း
- Auto build, test, deploy
- Docker container support

### 3. Code Review
- Merge Request
- Inline comments
- Approval workflow

### 4. Project Management
- Issue tracking
- Boards (Kanban)
- Milestones
- Epics

### 5. Security
- SAST (Static Application Security Testing)
- DAST (Dynamic Application Security Testing)
- Dependency scanning
- Container scanning

### 6. Package & Container Registry
- Docker images
- npm, Maven, PyPI packages

---

## 📊 GitLab Editions

| Edition | စျေးနှုန်း | အင်္ဂါရပ် |
|---------|----------|---------|
| **Free** | အခမဲ့ | Core features, CI/CD minutes |
| **Premium** | $29/user/month | Advanced code review, project management |
| **Ultimate** | $99/user/month | Security, compliance, portfolio management |

> 💡 **အကြံပြုချက်**: လေ့လာရန် Free plan က လုံလောက်ပါတယ်။

---

## 🌐 GitLab.com vs Self-hosted

### GitLab.com (SaaS)
- စာရင်းသွင်းပြီး ချက်ချင်း သုံးနိုင်တယ်
- Server စီမံခန့်ခွဲစရာ မလိုပါ
- Free tier ရှိတယ်

### Self-hosted GitLab
- ကိုယ်ပိုင် server မှာ ထည့်သွင်းတယ်
- ဒေတာ ထိန်းချုပ်မှု ပိုများတယ်
- Enterprise features ပိုရတယ်

---

## 🎯 GitLab Workflow

```
1. Project ဖန်တီး
      ↓
2. Code ရေး (local မှာ)
      ↓
3. Push (GitLab ထဲ)
      ↓
4. Merge Request ဖန်တီး
      ↓
5. Code Review
      ↓
6. CI/CD Pipeline run
      ↓
7. Merge → Deploy
```

---

## 📝 အနှစ်ချုပ်

- GitLab က **DevOps platform** တစ်ခု ဖြစ်တယ်
- Git hosting + CI/CD + Project management အားလုံး ပါတယ်
- Free plan နဲ့ စတင် လေ့လာနိုင်တယ်
- GitHub ထက် built-in features ပိုများတယ်
- Self-hosted version လည်း ရှိတယ်

---

**နောက်အခန်း**: [Branch စီမံခြင်း →](../02-git-fundamentals/01-branching.md)
