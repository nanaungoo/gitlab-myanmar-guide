# Container Registry

## 📌 အကျဉ်းချုပ်

**GitLab Container Registry** ဆိုတာ Docker images တွေကို သိမ်းဆည်းနိုင်တဲ့ built-in registry ဖြစ်ပါတယ်။

---

## 🐳 Docker Image ထည့်သွင်းခြင်း

### အဆင့် ၁ — Login

```bash
docker login registry.gitlab.com
```

### အဆင့် ၂ — Image Build

```bash
docker build -t registry.gitlab.com/username/project/image-name:tag .
```

### အဆင့် ၃ — Push

```bash
docker push registry.gitlab.com/username/project/image-name:tag
```

### အဆင့် ၄ — Pull

```bash
docker pull registry.gitlab.com/username/project/image-name:tag
```

---

## 📄 CI/CD ဖြင့် Auto Build

```yaml
build-image:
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
  only:
    - main
```

---

## 📋 Registry Browser

Project > **Packages & registries** > **Container registry** မှာ:
- Image list
- Tag list
- Image size
- Last updated

---

## 📝 အနှစ်ချုပ်

- GitLab မှာ built-in container registry ပါဝင်တယ်
- Docker images ကို project-level မှာ သိမ်းနိုင်တယ်
- CI/CD ဖြင့် auto build + push လုပ်နိုင်တယ်
- `$CI_REGISTRY_IMAGE` variable ဖြင့် image path ရနိုင်တယ်

---

**နောက်အခန်း**: [Package Registry →](./05-package-registry.md)
