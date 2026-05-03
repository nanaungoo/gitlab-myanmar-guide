# CI/CD မိတ်ဆက်

## 📌 အကျဉ်းချုပ်

**CI/CD** ဆိုတာ **Continuous Integration / Continuous Deployment** ဖြစ်ပါတယ်။ ကုဒ်ပြောင်းလဲမှုတိုင်းကို အလိုအလျောက် build, test, deploy လုပ်ပေးတဲ့ system ဖြစ်ပါတယ်။

---

## 🔄 CI vs CD

| | CI (Continuous Integration) | CD (Continuous Deployment) |
|---|---|---|
| **လုပ်ဆောင်ချက်** | ကုဒ်ပြောင်းလဲမှုကို အလိုအလျောက် build & test | အောင်မြင်တဲ့ ကုဒ်ကို အလိုအလျောက် deploy |
| **ရည်ရွယ်ချက်** | Bug စောစော ဖမ်းမိအောင် | Manual intervention မပါဘဲ release |

---

## 🎯 CI/CD ဘာကြောင့် အရေးကြီးလဲ?

### CI/CD မရှိရင်:

```
1. ကုဒ်ရေးတယ်
2. Local မှာ test လုပ်တယ် (မေ့ကျန်ခဲ့ရင်?)
3. Manual deploy လုပ်တယ် (အမှားဖြစ်နိုင်)
4. Production မှာ bug တွေ့တယ် 😱
```

### CI/CD ရှိရင်:

```
1. ကုဒ်ရေးတယ်
2. Push လုပ်တယ်
3. Pipeline က test အလိုအလျောက် run
4. Test pass → အလိုအလျောက် deploy ✅
```

---

## 🏗️ CI/CD Pipeline အဆင့်များ

```
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│  Build   │───→│  Test    │───→│  Deploy  │───→│ Monitor │
│          │    │          │    │ (Staging)│    │         │
└─────────┘    └─────────┘    └─────────┘    └─────────┘
                              │
                              ▼
                         ┌─────────┐
                         │ Deploy   │
                         │(Production)│
                         └─────────┘
```

| Stage | လုပ်ဆောင်ချက် |
|-------|-------------|
| **Build** | ကုဒ်ကို compile/build |
| **Test** | Unit test, integration test |
| **Deploy** | Server ထဲ deploy |
| **Monitor** | အလုပ်လုပ်ပုံ စောင့်ကြည့် |

---

## 📄 .gitlab-ci.yml

GitLab CI/CD ရဲ့ configuration file က `.gitlab-ci.yml` ဖြစ်ပါတယ်။ Project root ထဲမှာ ထားပါတယ်။

### အခြေခံ ဥပမာ

```yaml
# .gitlab-ci.yml

stages:
  - build
  - test
  - deploy

build:
  stage: build
  script:
    - echo "Building..."
    - npm install

test:
  stage: test
  script:
    - echo "Testing..."
    - npm test

deploy:
  stage: deploy
  script:
    - echo "Deploying..."
    - npm run deploy
  only:
    - main
```

---

## 🏃 GitLab Runner

**Runner** ဆိုတာ CI/CD job တွေကို run ပေးတဲ့ agent ဖြစ်ပါတယ်။

| Runner အမျိုးအစား | ရှင်းလင်းချက် |
|----------------|-------------|
| **Shared Runner** | GitLab.com က ပေးတာ (free minutes ရှိ) |
| **Group Runner** | Group တစ်ခုလုံး သုံးနိုင် |
| **Project Runner** | Project တစ်ခုတည်း အတွက် |

---

## 📝 အနှစ်ချုပ်

- CI/CD က ကုဒ်ပြောင်းလဲမှုကို အလိုအလျောက် build/test/deploy လုပ်ပေးတယ်
- `.gitlab-ci.yml` ဖြင့် pipeline သတ်မှတ်နိုင်တယ်
- Stages: Build → Test → Deploy
- GitLab Runner က job တွေကို run ပေးတယ်

---

**နောက်အခန်း**: [.gitlab-ci.yml အခြေခံ →](./02-gitlab-ci-basics.md)
