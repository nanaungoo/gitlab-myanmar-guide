# Git Hooks နှင့် Automation

## 📌 အကျဉ်းချုပ်

**Git Hooks** ဆိုတာ Git event တွေဖြစ်တဲ့အခါ automatically run တဲ့ script များ ဖြစ်ပါတယ်။

---

## 🪝 Hook အမျိုးအစားများ

### Client-side Hooks

| Hook | Trigger အချိန် | သုံးပုံ |
|------|-------------|------|
| `pre-commit` | commit မတိုင်မီ | Lint, test |
| `prepare-commit-msg` | commit message မတိုင်မီ | Template |
| `commit-msg` | commit message ပြီးနောက် | Format check |
| `post-commit` | commit ပြီးနောက် | Notification |
| `pre-push` | push မတိုင်မီ | Test |

### Server-side Hooks

| Hook | Trigger အချိန် | သုံးပုံ |
|------|-------------|------|
| `pre-receive` | receive မတိုင်မီ | Policy check |
| `update` | branch update တိုင်း | Validation |
| `post-receive` | receive ပြီးနောက် | Notification |

---

## 📄 Local Hook ဖန်တီးခြင်း

### အဆင့် ၁ — Hook ဖိုင် ဖန်တီးပါ

```bash
# .git/hooks/ ထဲမှာ script ရေးပါ
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash
echo "Running linter..."
npm run lint
if [ $? -ne 0 ]; then
    echo "Lint failed! Commit aborted."
    exit 1
fi
EOF

chmod +x .git/hooks/pre-commit
```

### pre-commit Hook ဥပမာ

```bash
#!/bin/bash
# Code ကို lint စစ်ဆေးခြင်း

echo "🔍 Running ESLint..."
npx eslint . --max-warnings=0

if [ $? -ne 0 ]; then
    echo "❌ Lint check failed!"
    exit 1
fi

echo "✅ Lint check passed!"
```

### commit-msg Hook ဥပမာ

```bash
#!/bin/bash
# Commit message format စစ်ဆေးခြင်း

commit_msg=$(cat "$1")

# အနည်းဆုံး 10 စာလုံး ရှိရမယ်
if [ ${#commit_msg} -lt 10 ]; then
    echo "❌ Commit message too short (min 10 chars)"
    exit 1
fi
```

---

## 🌐 GitLab Server-side Hooks

### Push Rules (GitLab UI)

Settings > Repository > **Push rules** မှာ:

| Rule | ရှင်းလင်းချက် |
|------|-------------|
| **Branch name** | Branch အမည် pattern |
| **Commit message** | Commit message regex |
| **File size** | အများဆုံး ဖိုင်အရွယ် |
| **Deny secrets** | Credential push ပိတ် |

### Push Rules ဥပမာ

```
Branch name: ^(feature|bugfix|hotfix)/.+$
Commit message: ^(Add|Fix|Update|Remove|Refactor):
Max file size: 10 MB
```

---

## 🔧 Git Hooks Manager

### pre-commit (Python)

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
```

```bash
pip install pre-commit
pre-commit install
```

### Husky (Node.js)

```bash
npm install husky --save-dev
npx husky install
npx husky add .husky/pre-commit "npm run lint"
```

---

## 🤖 GitLab CI/CD Automation

### Scheduled Pipeline

Settings > CI/CD > **Schedules** မှာ:
- Cron expression ဖြင့် schedule သတ်မှတ်
- ဥပမာ: နေ့စဉ်, အပတ်စဉ်

```yaml
nightly-build:
  stage: build
  script:
    - npm run build
  only:
    - schedules
```

### Webhooks

Settings > Webhooks မှာ:
- Event trigger ဖြင့် external URL ခေါ်ဆိုခြင်း
- ဥပမာ: Slack notification, deploy trigger

---

## 📝 အနှစ်ချုပ်

- Git Hooks က Git event တွေဖြစ်တဲ့အခါ run တဲ့ script
- Client-side hooks (local) နှင့် server-side hooks ရှိတယ်
- Push rules ဖြင့် server-side validation လုပ်နိုင်တယ်
- pre-commit, Husky ဖြင့် hook management လွယ်ကူစေတယ်

---

**နောက်အခန်း**: [လေ့ကျင့်ခန်း ၁ — Basic Workflow →](../08-exercises/01-basic-workflow.md)
