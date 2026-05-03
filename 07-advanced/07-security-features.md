# Security Features

## 📌 အကျဉ်းချုပ်

GitLab မှာ application security စစ်ဆေးရန် built-in tools အမျိုးမျိုး ပါဝင်ပါတယ်။

---

## 🛡️ Security Scanner အမျိုးအစားများ

| Scanner | ရှင်းလင်းချက် | အဆင့် |
|---------|-------------|-------|
| **SAST** | Static code analysis | Free |
| **DAST** | Dynamic application testing | Ultimate |
| **Dependency Scanning** | Library vulnerability check | Ultimate |
| **Container Scanning** | Docker image vulnerability | Ultimate |
| **Secret Detection** | Credential leak detection | Free |
| **License Compliance** | License policy check | Ultimate |
| **Coverage Fuzzing** | Fuzz testing | Ultimate |

---

## 🔍 SAST (Static Application Security Testing)

ကုဒ်ကို run မလုပ်ဘဲ analysis လုပ်ပြီး vulnerability ရှာပေးပါတယ်။

```yaml
include:
  - template: Jobs/SAST.gitlab-ci.yml
```

### ရှာဖွေပေးတဲ့ ပြဿနာများ

- SQL Injection
- Cross-Site Scripting (XSS)
- Hardcoded credentials
- Insecure crypto

---

## 🌐 DAST (Dynamic Application Security Testing)

Run နေတဲ့ application ကို test လုပ်ပြီး vulnerability ရှာပေးပါတယ်။

```yaml
include:
  - template: Jobs/DAST.gitlab-ci.yml

dast:
  variables:
    DAST_WEBSITE: https://staging.example.com
```

---

## 📦 Dependency Scanning

Third-party library တွေထဲက vulnerability ရှာပေးပါတယ်။

```yaml
include:
  - template: Jobs/Dependency-Scanning.gitlab-ci.yml
```

---

## 🐳 Container Scanning

Docker image ထဲက OS package vulnerability ရှာပေးပါတယ်။

```yaml
include:
  - template: Jobs/Container-Scanning.gitlab-ci.yml

container_scanning:
  variables:
    CS_IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
```

---

## 🔑 Secret Detection

ကုဒ်ထဲမှာ credential တွေ ပါမပါ စစ်ဆေးပေးပါတယ်။

```yaml
include:
  - template: Jobs/Secret-Detection.gitlab-ci.yml
```

### ရှာဖွေပေးတဲ့ Secrets

- API keys
- Passwords
- Private keys
- Tokens

---

## 📊 Security Dashboard

Project > **Security & Compliance** > **Dashboard** မှာ:
- Vulnerability list
- Severity levels (Critical, High, Medium, Low)
- Trend over time
- Remediation guidance

---

## 🚫 Push Protection

GitLab က credential push ကို ကာကွယ်ပေးပါတယ်:

```
remote: ERROR: This push contains secrets!
remote: - Detected: AWS Access Key
remote: Please remove the secret and try again.
```

---

## 📝 အနှစ်ချုပ်

- SAST, DAST, Dependency/Container Scanning, Secret Detection ပါဝင်တယ်
- CI/CD template include ဖြင့် အလွယ်တကူ ဖွင့်နိုင်တယ်
- Security Dashboard မှာ vulnerability ခြုံငုံ ကြည့်နိုင်တယ်
- Push protection ဖြင့် credential leak ကာကွယ်ပေးတယ်

---

**နောက်အခန်း**: [Git Hooks နှင့် Automation →](./08-git-hooks.md)
