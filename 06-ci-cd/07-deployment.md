# Deployment လုပ်ခြင်း

## 📌 အကျဉ်းချုပ်

CI/CD pipeline ဖြင့် application ကို server ထဲ automatically deploy လုပ်ပုံ ရှင်းပြပါမယ်။

---

## 🚀 Deployment နည်းလမ်းများ

### 1. SSH Deployment

```yaml
deploy_production:
  stage: deploy
  script:
    - ssh user@server "cd /app && git pull && npm install && pm2 restart all"
  environment:
    name: production
    url: https://example.com
  only:
    - main
  when: manual
```

### 2. Docker Deployment

```yaml
deploy:
  stage: deploy
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - ssh user@server "docker pull $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA && docker-compose up -d"
  only:
    - main
```

### 3. Kubernetes Deployment

```yaml
deploy:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl set image deployment/my-app my-app=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - kubectl rollout status deployment/my-app
  environment:
    name: production
  only:
    - main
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
    on_stop: stop_staging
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

stop_staging:
  stage: deploy
  script:
    - echo "Stopping staging"
  environment:
    name: staging
    action: stop
  when: manual
```

---

## 🔄 Deployment Strategies

### Rolling Update

```yaml
deploy:
  script:
    - kubectl set image deployment/app app=$IMAGE --record
    - kubectl rollout status deployment/app
```

### Blue-Green

```yaml
deploy_green:
  script:
    - kubectl apply -f k8s-green.yaml
    - kubectl rollout status deployment/app-green

switch_traffic:
  script:
    - kubectl patch service app -p '{"spec":{"selector":{"version":"green"}}}'
  when: manual
```

### Canary

```yaml
deploy_canary:
  script:
    - kubectl apply -f k8s-canary.yaml  # 10% traffic
  environment:
    name: canary

deploy_full:
  script:
    - kubectl apply -f k8s-full.yaml  # 100% traffic
  when: manual
```

---

## 📊 Deployment Dashboard

GitLab > Deployments > Environments မှာ:
- Environment list
- Deployment history
- Rollback button
- Monitoring links

---

## ⏪ Rollback

```bash
# GitLab UI မှာ
# Environments > Environment > Rollback

# Kubernetes
kubectl rollout undo deployment/app

# Git revert + redeploy
git revert HEAD
git push
```

---

## 📝 အနှစ်ချုပ်

- SSH, Docker, Kubernetes ဖြင့် deploy နိုင်တယ်
- Environments ဖြင့် staging/production ခွဲနိုင်တယ်
- Rolling, Blue-Green, Canary strategies ရှိတယ်
- `when: manual` ဖြင့် production deploy ကို manual approve လုပ်နိုင်တယ်

---

**နောက်အခန်း**: [Groups နှင့် Subgroups →](../07-advanced/01-groups-subgroups.md)
