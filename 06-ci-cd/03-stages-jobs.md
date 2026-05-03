# Stages နှင့် Jobs

## 📌 အကျဉ်းချုပ်

**Stages** ဆိုတာ pipeline ရဲ့ အဆင့်များ ဖြစ်ပြီး **Jobs** ဆိုတာ တစ်ခုချင်းစီ run တဲ့ အလုပ်များ ဖြစ်ပါတယ်။

---

## 🏗️ Stages

```yaml
stages:
  - build
  - test
  - deploy
```

### Stage အလုပ်လုပ်ပုံ

```
Stage: build     →  Stage: test     →  Stage: deploy
Job: compile       Job: unit-test     Job: deploy-prod
Job: lint          Job: integration   Job: deploy-staging
```

- Stage တစ်ခုထဲက job အားလုံး **ပြီးမြောက်မှ** နောက် stage ဆက်တယ်
- Stage တစ်ခုထဲက job တွေက **parallel** run တယ်

---

## 📋 Jobs

### Job ဖန်တီးခြင်း

```yaml
job-name:
  stage: build
  script:
    - echo "Hello"
```

### Job အများအပြား

```yaml
build-app:
  stage: build
  script:
    - npm install
    - npm run build

build-docs:
  stage: build
  script:
    - mkdocs build

unit-test:
  stage: test
  script:
    - npm test

integration-test:
  stage: test
  script:
    - npm run test:integration
```

---

## 🔄 Job Control

### `when` — Run timing

```yaml
# ပုံမှန် (default)
job1:
  when: on_success

# အမြဲ run
job2:
  when: always

# Manual trigger
deploy:
  when: manual

# Previous job fail ရင်
cleanup:
  when: on_failure

# Delay
delay-job:
  when: delayed
  start_in: 30 minutes
```

### `allow_failure`

```yaml
lint:
  script:
    - eslint .
  allow_failure: true  # fail လည်း pipeline ဆက်တယ်
```

### `retry`

```yaml
test:
  script:
    - npm test
  retry: 2  # fail ရင် 2 ကြိမ် ထပ်ကြိုးစား
```

---

## 🔗 Job Dependencies

### `dependencies`

```yaml
build:
  stage: build
  artifacts:
    paths:
      - dist/

test:
  stage: test
  dependencies:
    - build  # build job ရဲ့ artifacts ကို ယူသုံး
  script:
    - test -d dist
```

### `needs` (DAG)

```yaml
build:
  stage: build
  script:
    - npm run build

test:
  stage: test
  needs: [build]  # build ပြီးမှ run
  script:
    - npm test

deploy:
  stage: deploy
  needs: [test]  # test ပြီးမှ run
  script:
    - echo "Deploying"
```

---

## 🎭 Parallel & Matrix

### Parallel Jobs

```yaml
test:
  stage: test
  parallel: 3
  script:
    - echo "Test suite $CI_NODE_INDEX"
```

### Matrix Jobs

```yaml
test:
  stage: test
  parallel:
    matrix:
      - NODE_VERSION: ["16", "18", "20"]
  image: node:$NODE_VERSION
  script:
    - node --version
```

---

## 📝 အနှစ်ချုပ်

- Stages က pipeline အဆင့်များ (build → test → deploy)
- Jobs က stage ထဲက အလုပ်များ
- `when` ဖြင့် job run timing ထိန်းချုပ်နိုင်တယ်
- `needs` ဖြင့် DAG dependency သတ်မှတ်နိုင်တယ်

---

**နောက်အခန်း**: [Variables နှင့် Secrets →](./04-variables-secrets.md)
