# Variables နှင့် Secrets

## 📌 အကျဉ်းချုပ်

CI/CD pipeline မှာ configuration values နှင့် sensitive data တွေကို manage လုပ်ပုံ ရှင်းပြပါမယ်။

---

## 🔤 Variables အမျိုးအစားများ

### 1. `.gitlab-ci.yml` ထဲမှာ

```yaml
variables:
  APP_NAME: my-app
  NODE_ENV: production
  DEBUG: "false"
```

### 2. GitLab UI — Project Variables

1. Settings > CI/CD > **Variables**
2. **Add variable** နှိပ်ပါ
3. ဖြည့်ပါ:

| အချက်အလက် | ဖြည့်ရန် |
|------------|---------|
| **Key** | Variable အမည် |
| **Value** | Value |
| **Type** | Variable (သို့) File |
| **Environment scope** | All (သို့) specific environment |
| **Protect variable** | Protected branch မှာသာ |
| **Mask variable** | Log မှာ ဖျက်ကွယ်ပေး |

---

## 🔐 Protected Variables

```yaml
# Protected variable က protected branch/tag မှာသာ ရနိုင်တယ်
# ဥပမာ: production deploy key
```

Settings မှာ **Protect variable** checkbox စစ်ဆေးပါ။

---

## 🙈 Masked Variables

Log ထဲမှာ value ကို ဖျက်ကွယ်ပေးပါတယ်:

```
$ echo $SECRET_KEY
[SECRET_KEY]  # ပြမပေးပါ
```

> ⚠️ **ကန့်သတ်ချက်**: Value က base64-encoded ဖြစ်ရပြီး 8 စာလုံးထက် ပိုရပါမယ်။

---

## 📋 CI/CD Variables

### Predefined Variables

| Variable | ရှင်းလင်းချက် |
|----------|-------------|
| `CI` | `true` (GitLab CI ထဲမှာ run) |
| `CI_COMMIT_BRANCH` | Branch အမည် |
| `CI_COMMIT_TAG` | Tag အမည် |
| `CI_COMMIT_SHA` | Full commit SHA |
| `CI_COMMIT_SHORT_SHA` | Short SHA (8 chars) |
| `CI_COMMIT_MESSAGE` | Commit message |
| `CI_PIPELINE_ID` | Pipeline ID |
| `CI_PIPELINE_SOURCE` | Pipeline trigger source |
| `CI_PROJECT_NAME` | Project အမည် |
| `CI_PROJECT_PATH` | Project path |
| `CI_PROJECT_URL` | Project URL |
| `CI_REGISTRY` | Container registry URL |
| `CI_REGISTRY_IMAGE` | Registry image path |
| `CI_ENVIRONMENT_NAME` | Environment အမည် |
| `CI_JOB_ID` | Job ID |
| `CI_JOB_NAME` | Job အမည် |
| `CI_JOB_STAGE` | Stage အမည် |
| `CI_RUNNER_DESCRIPTION` | Runner description |

---

## 🔑 Secrets Management

### နည်းလမ်း ၁ — GitLab CI/CD Variables

```
Settings > CI/CD > Variables

Key: DATABASE_URL
Value: postgres://user:pass@host/db
Type: Variable
Masked: ✅
Protected: ✅
```

### နည်းလမ်း ၉ — HashiCorp Vault (Premium)

```yaml
secrets:
  DATABASE_URL:
    vault: production/db/url
```

### နည်းလမ်း ၃ — External Secrets

```yaml
include:
  - template: Jobs/Secret-Detection.gitlab-ci.yml
```

---

## 🌍 Environments

```yaml
deploy_staging:
  stage: deploy
  script:
    - echo "Deploying to staging"
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - develop

deploy_production:
  stage: deploy
  script:
    - echo "Deploying to production"
  environment:
    name: production
    url: https://example.com
  when: manual
  only:
    - main
```

---

## 📝 အနှစ်ချုပ်

- Variables ကို `.gitlab-ci.yml` သို့မဟုတ် GitLab UI မှာ သတ်မှတ်နိုင်တယ်
- Sensitive data အတွက် masked + protected variables သုံးပါ
- Predefined variables တွေ pipeline context ပေးတယ်
- Environments ဖြင့် staging/production deploy ခွဲနိုင်တယ်

---

**နောက်အခန်း**: [Runner များ →](./05-runners.md)
