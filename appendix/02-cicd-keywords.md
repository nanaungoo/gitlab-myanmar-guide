# GitLab CI/CD Keyword Reference

## 📌 Job Keywords

| Keyword | ရှင်းလင်းချက် |
|---------|-------------|
| `script` | Run မယ့် command များ |
| `image` | Docker image |
| `stage` | Job ရဲ့ stage |
| `variables` | Environment variables |
| `before_script` | Job မတိုင်မီ run |
| `after_script` | Job ပြီးနောက် run |
| `artifacts` | ထုတ်လုပ်ထားတဲ့ ဖိုင်များ |
| `cache` | Dependency cache |
| `services` | Docker services |
| `tags` | Runner tags |
| `only` | Branch/event filter |
| `except` | ခြွင်းချက် |
| `rules` | Conditional execution |
| `when` | Run timing |
| `allow_failure` | Fail ခွင့်ပြုမပြု |
| `retry` | ထပ်ကြိုးစားအကြိမ်ရေ |
| `timeout` | အချိန်ကန့်သတ် |
| `parallel` | Parallel job အရေအတွက် |
| `needs` | DAG dependency |
| `dependencies` | Artifact dependency |
| `coverage` | Coverage regex |
| `environment` | Deployment environment |
| `resource_group` | Resource group |

---

## 📋 Pipeline Keywords

| Keyword | ရှင်းလင်းချက် |
|---------|-------------|
| `stages` | Stage အစီအစဉ် |
| `default` | Default job settings |
| `include` | External config include |
| `workflow` | Pipeline rules |

---

## 🔧 `rules` Syntax

```yaml
job:
  script: echo "Hello"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: always
    - if: $CI_MERGE_REQUEST_IID
      when: always
    - if: $CI_COMMIT_TAG
      when: never
    - when: never
```

### Rule Keywords

| Keyword | ရှင်းလင်းချက် |
|---------|-------------|
| `if` | Condition |
| `changes` | ဖိုင်ပြောင်းလဲမှု |
| `exists` | ဖိုင်ရှိမရှိ |
| `when` | Run timing |
| `allow_failure` | Fail ခွင့် |

---

## 📦 `artifacts` Keywords

```yaml
artifacts:
  paths:
    - dist/
    - build/
  exclude:
    - dist/**/*.map
  expire_in: 1 week
  name: "$CI_COMMIT_REF_NAME"
  when: on_success
  reports:
    junit: junit.xml
    coverage_report:
      coverage_format: cobertura
      path: coverage.xml
    dotenv: build.env
```

---

## 💾 `cache` Keywords

```yaml
cache:
  key:
    files:
      - package-lock.json
    prefix: $CI_COMMIT_REF_SLUG
  paths:
    - node_modules/
  policy: pull-push
  fallback_keys:
    - $CI_COMMIT_REF_SLUG
    - default
```

---

## 🌍 `environment` Keywords

```yaml
environment:
  name: production
  url: https://example.com
  on_stop: stop_job
  auto_stop_in: 1 week
  kubernetes:
    namespace: production
  deployment_tier: production
```

---

## 📎 `include` Types

```yaml
# Local file
include:
  - local: '.gitlab/ci/build.yml'

# Remote URL
include:
  - remote: 'https://example.com/ci.yml'

# Template
include:
  - template: Jobs/SAST.gitlab-ci.yml

# Project file
include:
  - project: 'my-group/my-project'
    ref: main
    file: '/templates/.gitlab-ci.yml'

# Component
include:
  - component: gitlab.com/components/sast@1.0.0
```

---

## 🔤 Predefined Variables

| Variable | ရှင်းလင်းချက် |
|----------|-------------|
| `CI` | `true` |
| `CI_COMMIT_BRANCH` | Branch အမည် |
| `CI_COMMIT_TAG` | Tag အမည် |
| `CI_COMMIT_SHA` | Full SHA |
| `CI_COMMIT_SHORT_SHA` | Short SHA (8) |
| `CI_COMMIT_MESSAGE` | Commit message |
| `CI_COMMIT_AUTHOR` | Commit author |
| `CI_PIPELINE_ID` | Pipeline ID |
| `CI_PIPELINE_SOURCE` | Source (push, web, etc.) |
| `CI_PROJECT_ID` | Project ID |
| `CI_PROJECT_NAME` | Project အမည် |
| `CI_PROJECT_PATH` | Project path |
| `CI_PROJECT_URL` | Project URL |
| `CI_PROJECT_NAMESPACE` | Namespace |
| `CI_REGISTRY` | Registry URL |
| `CI_REGISTRY_IMAGE` | Image path |
| `CI_REGISTRY_USER` | Registry user |
| `CI_REGISTRY_PASSWORD` | Registry password |
| `CI_JOB_ID` | Job ID |
| `CI_JOB_NAME` | Job အမည် |
| `CI_JOB_STAGE` | Stage အမည် |
| `CI_JOB_TOKEN` | Job token |
| `CI_RUNNER_ID` | Runner ID |
| `CI_RUNNER_DESCRIPTION` | Runner description |
| `CI_ENVIRONMENT_NAME` | Environment အမည် |
| `CI_ENVIRONMENT_SLUG` | Environment slug |
| `CI_NODE_INDEX` | Parallel node index |
| `CI_NODE_TOTAL` | Parallel node total |
| `CI_MERGE_REQUEST_IID` | MR IID |
| `CI_MERGE_REQUEST_TITLE` | MR title |
| `CI_DEFAULT_BRANCH` | Default branch |

---

## 🧩 Template Examples

### Node.js

```yaml
image: node:18

stages:
  - test
  - build

test:
  stage: test
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/
  script:
    - npm ci
    - npm test

build:
  stage: build
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
```

### Python

```yaml
image: python:3.11

stages:
  - test
  - lint

test:
  stage: test
  script:
    - pip install -r requirements.txt
    - pytest

lint:
  stage: lint
  script:
    - pip install flake8
    - flake8 .
```

### Docker

```yaml
build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
```
