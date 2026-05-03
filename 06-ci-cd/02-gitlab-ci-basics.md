# .gitlab-ci.yml အခြေခံ

## 📌 အကျဉ်းချုပ်

`.gitlab-ci.yml` ဆိုတာ GitLab CI/CD pipeline ရဲ့ configuration file ဖြစ်ပါတယ်။ Project root ထဲမှာ ထားပါတယ်။

---

## 📄 YAML Syntax

```yaml
# မှတ်ချက်

key: value
key:
  - item1
  - item2

nested:
  key: value
```

---

## 🏗️ .gitlab-ci.yml ဖွင့်အစ

```yaml
# Image (Docker image)
image: node:18

# Stages
stages:
  - build
  - test
  - deploy

# Variables
variables:
  NODE_ENV: production

# Jobs
build:
  stage: build
  script:
    - npm install
    - npm run build

test:
  stage: test
  script:
    - npm test

deploy:
  stage: deploy
  script:
    - echo "Deploying..."
  only:
    - main
```

---

## 📋 Job Structure

```yaml
job-name:
  stage: build
  image: node:18
  variables:
    KEY: value
  before_script:
    - echo "Before main script"
  script:
    - echo "Main script"
  after_script:
    - echo "After main script"
  artifacts:
    paths:
      - dist/
  only:
    - main
  except:
    - develop
  tags:
    - docker
  allow_failure: false
  when: on_success
```

---

## 🔧 Keyword Reference

### အဓိက Keywords

| Keyword | ရှင်းလင်းချက် |
|---------|-------------|
| `image` | Docker image |
| `stages` | Pipeline stage များ |
| `script` | Run မယ့် command များ |
| `before_script` | Job မတိုင်မီ run |
| `after_script` | Job ပြီးနောက် run |
| `variables` | Environment variables |
| `only` | Branch/event filter |
| `except` | ခြွင်းချက် |
| `tags` | Runner tag |
| `artifacts` | ထုတ်လုပ်ထားတဲ့ ဖိုင်များ |
| `cache` | Dependency cache |
| `dependencies` | Job dependency |
| `needs` | DAG dependency |
| `when` | Run timing |
| `allow_failure` | Fail ခွင့်ပြုမပြု |
| `retry` | ထပ်ကြိုးစားအကြိမ်ရေ |
| `timeout` | အချိန်ကန့်သတ် |

---

## 🖼️ Image

```yaml
# Global image
image: node:18

# Per-job image
build:
  image: python:3.11
  script:
    - python --version
```

---

## 📦 Stages

```yaml
stages:
  - build
  - test
  - deploy
  - notify

# တစ်ခုချင်းစီက stage အတိုင်း run ပါတယ်:
# build → test → deploy → notify
```

---

## 🔤 Variables

```yaml
# Global variables
variables:
  APP_NAME: my-app
  NODE_ENV: production

# Job-level variables
test:
  variables:
    TEST_ENV: staging
  script:
    - echo $APP_NAME
    - echo $TEST_ENV
```

### Predefined Variables

| Variable | ရှင်းလင်းချက် |
|----------|-------------|
| `$CI_COMMIT_BRANCH` | Branch အမည် |
| `$CI_COMMIT_SHA` | Commit hash |
| `$CI_COMMIT_MESSAGE` | Commit message |
| `$CI_PIPELINE_ID` | Pipeline ID |
| `$CI_PROJECT_NAME` | Project အမည် |
| `$CI_REGISTRY_IMAGE` | Container registry image |

---

## 📎 Artifacts

```yaml
build:
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
      - build/
    expire_in: 1 week
```

---

## 📝 အနှစ်ချုပ်

- `.gitlab-ci.yml` က pipeline configuration file
- `image`, `stages`, `script` က အဓိက keywords
- Variables ဖြင့် configurable ဖြစ်အောင် လုပ်နိုင်တယ်
- Artifacts ဖြင့် build output သိမ်းနိုင်တယ်

---

**နောက်အခန်း**: [Stages နှင့် Jobs →](./03-stages-jobs.md)
