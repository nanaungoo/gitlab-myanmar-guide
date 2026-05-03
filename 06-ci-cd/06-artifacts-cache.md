# Artifact နှင့် Cache

## 📌 အကျဉ်းချုပ်

**Artifacts** ဆိုတာ job တစ်ခု ပြီးနောက် ထုတ်လုပ်ထားတဲ့ ဖိုင်များ ဖြစ်ပြီး **Cache** ဆိုတာ dependency တွေကို အကြိမ်ကြိမ် download မလုပ်အောင် သိမ်းထားတာ ဖြစ်ပါတယ်။

---

## 📦 Artifacts

### Artifacts ဖန်တီးခြင်း

```yaml
build:
  stage: build
  script:
    - npm install
    - npm run build
  artifacts:
    paths:
      - dist/
      - build/
    expire_in: 1 week
```

### Artifact Keywords

| Keyword | ရှင်းလင်းချက် |
|---------|-------------|
| `paths` | သိမ်းမယ့် ဖိုင်/ဖိုလ်ဒါ |
| `expire_in` | သက်တမ်းကုန်ချိန် |
| `name` | Artifact အမည် |
| `when` | ဘယ်အခါ သိမ်းမလဲ |
| `reports` | Test reports |

### နောက် Job မှာ Artifacts သုံးခြင်း

```yaml
build:
  stage: build
  artifacts:
    paths:
      - dist/

test:
  stage: test
  dependencies:
    - build
  script:
    - ls dist/  # build artifacts ကို ကြည့်နိုင်
    - npm test
```

### Test Reports

```yaml
test:
  stage: test
  script:
    - npm test -- --coverage
  artifacts:
    reports:
      junit: junit.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml
```

---

## 💾 Cache

### Cache သုံးခြင်း

```yaml
# Node.js dependencies cache
build:
  stage: build
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/
  script:
    - npm install
    - npm run build
```

### Cache Keywords

| Keyword | ရှင်းလင်းချက် |
|---------|-------------|
| `key` | Cache key (default: default) |
| `paths` | Cache မယ့် ဖိုလ်ဒါ |
| `policy` | pull (default), push, pull-push |

### Cache Key Types

```yaml
# Default key
cache:
  paths:
    - node_modules/

# Branch-based key
cache:
  key: $CI_COMMIT_REF_SLUG
  paths:
    - node_modules/

# File-based key
cache:
  key:
    files:
      - package-lock.json
  paths:
    - node_modules/
```

---

## 🆚 Artifact vs Cache

| အင်္ဂါရပ် | Artifact | Cache |
|---------|---------|-------|
| **ရည်ရွယ်ချက်** | Build output သိမ်းဆည်း | Dependency အကြိမ်ကြိမ် download မလုပ်အောင် |
| **သက်တမ်း** | expire_in ဖြင့် သတ်မှတ် | ပုံမှန် ရက် ၃၀ |
| **ပို့ခြင်း** | နောက် job သို့ ပို့ပေး | ကိုယ်တိုင် pull |
| **ဥပမာ** | build output, test reports | node_modules, .m2 |

---

## 📋 ဥပမာ — Full Pipeline

```yaml
stages:
  - install
  - build
  - test

install:
  stage: install
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/
    policy: push
  script:
    - npm ci

build:
  stage: build
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/
    policy: pull
  artifacts:
    paths:
      - dist/
  script:
    - npm run build

test:
  stage: test
  dependencies:
    - build
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/
    policy: pull
  script:
    - npm test
```

---

## 📝 အနှစ်ချုပ်

- Artifact က job output သိမ်းဆည်းပြီး နောက် job သို့ ပို့ပေးတယ်
- Cache က dependency download ကို အရှိန်မြှင့်ပေးတယ်
- Artifact: `paths`, `expire_in`
- Cache: `key`, `paths`, `policy`

---

**နောက်အခန်း**: [Deployment လုပ်ခြင်း →](./07-deployment.md)
