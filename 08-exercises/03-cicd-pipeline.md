# လေ့ကျင့်ခန်း ၃ — CI/CD Pipeline

## 📌 ရည်ရွယ်ချက်

`.gitlab-ci.yml` ဖြင့် CI/CD pipeline ဖန်တီးခြင်းကို လေ့ကျင့်ပါမယ်။

---

## 🎯 လေ့ကျင့်ခန်း အနှစ်ချုပ်

| အချက်အလက် | ဖော်ပြချက် |
|-----------|-----------|
| **အချိန်** | ၃၀ မိနစ် |
| **အဆင့်** | အလယ်အလတ် |
| **လိုအပ်ချက်** | လေ့ကျင့်ခန်း ၂ ပြီးမြောက်ရန် |

---

## 📝 အဆင့်ဆင့် လေ့ကျင့်ခြင်း

### အဆင့် ၁ — CI Pipeline ဖန်တီးပါ

Project root ထဲမှာ `.gitlab-ci.yml` ဖိုင် ဖန်တီးပါ:

```yaml
# .gitlab-ci.yml

image: node:18

stages:
  - lint
  - test
  - build
  - deploy

# Cache node_modules
cache:
  key:
    files:
      - package-lock.json
  paths:
    - node_modules/

# Lint Stage
lint:
  stage: lint
  script:
    - echo "🔍 Running linter..."
    - echo "Lint passed!" # လက်တွေ့မှာ eslint သုံးပါ
  rules:
    - if: $CI_MERGE_REQUEST_IID
    - if: $CI_COMMIT_BRANCH == "main"

# Test Stage
unit-test:
  stage: test
  script:
    - echo "🧪 Running unit tests..."
    - node calculator.test.js
  rules:
    - if: $CI_MERGE_REQUEST_IID
    - if: $CI_COMMIT_BRANCH == "main"

integration-test:
  stage: test
  script:
    - echo "🔗 Running integration tests..."
    - echo "Integration tests passed!"
  rules:
    - if: $CI_MERGE_REQUEST_IID
    - if: $CI_COMMIT_BRANCH == "main"

# Build Stage
build:
  stage: build
  script:
    - echo "🏗️ Building application..."
    - echo "Build completed!"
  artifacts:
    paths:
      - build/
    expire_in: 1 week
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

# Deploy Stage (manual)
deploy-staging:
  stage: deploy
  script:
    - echo "🚀 Deploying to staging..."
    - echo "Deployed to staging!"
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual

deploy-production:
  stage: deploy
  script:
    - echo "🚀 Deploying to production..."
    - echo "Deployed to production!"
  environment:
    name: production
    url: https://example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
```

### အဆင့် ၁.၁ — package.json ဖန်တီးပါ

```json
{
  "name": "my-first-project",
  "version": "1.0.0",
  "description": "My first GitLab CI/CD project",
  "scripts": {
    "test": "node calculator.test.js",
    "build": "echo 'Building...'"
  }
}
```

### အဆင့် ၂ — Commit + Push

```bash
git add .gitlab-ci.yml package.json
git commit -m "Add: CI/CD pipeline configuration"
git push
```

### အဆင့် ၃ — Pipeline ကြည့်ပါ

1. GitLab > Project > **CI/CD > Pipelines**
2. သင့် pipeline ကို click လုပ်ပါ
3. Jobs တွေ run နေတာ ကြည့်ပါ

```
Pipeline #123
├── lint ✅ (10s)
├── test ✅ (15s)
│   ├── unit-test ✅ (8s)
│   └── integration-test ✅ (7s)
├── build ✅ (12s)
└── deploy ⏸️ (manual)
    ├── deploy-staging ⏸️
    └── deploy-production ⏸️
```

### အဆင့် ၄ — Pipeline Badge ထည့်ပါ

README.md ထဲမှာ:

```markdown
![Pipeline Status](https://gitlab.com/YOUR_USERNAME/my-first-project/badges/main/pipeline.svg)
```

### အဆင့် ၅ — MR ထဲမှာ Pipeline

Feature branch မှာ MR ဖန်တီးတဲ့အခါ pipeline အလိုအလျောက် run ပါတယ်:

```bash
git checkout -b feature/divide-improvement
# calculator.js ပြင်ဆင်
git add calculator.js
git commit -m "Improve: divide function with better error"
git push -u origin feature/divide-improvement
# MR ဖန်တီး — pipeline run
```

### အဆင့် ၆ — Manual Deploy

Pipeline page မှာ:
1. **deploy-staging** job ဘေးက ▶️ ခလုတ် နှိပ်ပါ
2. Staging deploy run ပါလိမ့်မယ်
3. ပြီးရင် **deploy-production** ကိုလည်း manual trigger လုပ်နိုင်ပါတယ်

---

## 📊 Pipeline Visualization

GitLab > CI/CD > Pipelines > Pipeline ကို click:

```
┌─────────┐    ┌─────────────────┐    ┌─────────┐    ┌──────────────────┐
│  Lint    │───→│      Test       │───→│  Build   │───→│     Deploy       │
│  ✅ 10s  │    │ ✅ unit (8s)    │    │  ✅ 12s  │    │ ⏸️ staging (m)   │
│          │    │ ✅ integ (7s)   │    │          │    │ ⏸️ production (m)│
└─────────┘    └─────────────────┘    └─────────┘    └──────────────────┘
```

---

## ✅ ပြီးမြောက်မှု စစ်ဆေးရန်

- [ ] `.gitlab-ci.yml` ဖန်တီးပြီးပြီ
- [ ] Pipeline အောင်မြင်စွာ run ပြီးပြီ
- [ ] Stages (lint → test → build → deploy) နားလည်ပြီ
- [ ] Manual deploy trigger လုပ်ပြီးပြီ
- [ ] Pipeline badge README ထဲ ထည့်ပြီးပြီ

---

## 💡 တိုးတက်အောင် လုပ်ကြည့်ပါ

1. Notification job ထပ်ထည့်ပါ (Slack webhook)
2. Coverage report ထည့်ပါ
3. Docker image build job ထပ်ထည့်ပါ
4. Scheduled pipeline (nightly test) ဖန်တီးပါ

---

**နောက် လေ့ကျင့်ခန်း**: [လေ့ကျင့်ခန်း ၄ — Full Project →](./04-full-project.md)
