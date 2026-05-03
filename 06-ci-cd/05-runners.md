# Runner များ

## 📌 အကျဉ်းချုပ်

**Runner** ဆိုတာ CI/CD jobs တွေကို run ပေးတဲ့ agent ဖြစ်ပါတယ်။ GitLab Runner ကို install လုပ်ပြီး jobs တွေ execute ပေးပါတယ်။

---

## 🏃 Runner အမျိုးအစားများ

| အမျိုးအစား | ရှင်းလင်းချက် | သုံးပုံ |
|-----------|-------------|------|
| **Shared Runner** | GitLab.com က ပေးတာ | အစပိုင်း လေ့လာသူ |
| **Group Runner** | Group တစ်ခုလုံး သုံးနိုင် | Team projects |
| **Project Runner** | Project တစ်ခုတည်း | Specific needs |

---

## ☁️ Shared Runner (GitLab.com)

GitLab.com က shared runner ပေးပါတယ်။ Free tier မှာ **400 minutes/month** ရှိပါတယ်။

### ဖွင့်ခြင်း

1. Project > Settings > CI/CD > **Runners**
2. **Shared runners** section မှာ toggle on

---

## 🖥️ Self-hosted Runner ထည့်သွင်းခြင်း

### အဆင့် ၁ — Registration Token ယူပါ

1. Project > Settings > CI/CD > **Runners**
2. **Project runners** > **New project runner** နှိပ်ပါ
3. Token ကို ကူးယူပါ

### အဆင့် ၂ — GitLab Runner Install လုပ်ပါ

```bash
# Linux
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
sudo apt install gitlab-runner

# macOS
brew install gitlab-runner

# Docker
docker run -d --name gitlab-runner --restart always \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  gitlab/gitlab-runner:latest
```

### အဆင့် ၃ — Register လုပ်ပါ

```bash
sudo gitlab-runner register
```

Prompt များ ဖြေပါ:

```
Enter the GitLab instance URL:
https://gitlab.com

Enter the registration token:
YOUR_TOKEN

Enter a description for the runner:
My Runner

Enter tags for the runner:
docker, linux

Enter an executor:
docker

Enter the default Docker image:
node:18
```

---

## 🔧 Executor အမျိုးအစားများ

| Executor | ရှင်းလင်းချက် |
|---------|-------------|
| **Shell** | Local shell မှာ run |
| **Docker** | Docker container ထဲ run |
| **Docker Machine** | Auto-scaling Docker |
| **Kubernetes** | K8s pod ထဲ run |
| **VirtualBox** | VM ထဲ run |
| **Parallels** | macOS VM |

> **အကြံပြုချက်**: Docker executor က အကောင်းဆုံး ဖြစ်ပါတယ်။

---

## 🏷️ Runner Tags

Runner တွေကို tag ဖြင့် ခွဲခြားနိုင်ပါတယ်:

```yaml
# Runner tag: docker, linux
test:
  tags:
    - docker
  script:
    - npm test

# Runner tag: gpu, ml
train-model:
  tags:
    - gpu
  script:
    - python train.py
```

---

## 📊 Runner Monitoring

Project > Settings > CI/CD > **Runners** မှာ:
- Runner status (online/offline)
- Last contact time
- Assigned projects
- Tags

---

## 📝 အနှစ်ချုပ်

- Runner က CI/CD jobs run ပေးတဲ့ agent
- Shared Runner (GitLab.com) နှင့် Self-hosted Runner ရှိတယ်
- Docker executor က အကြံပြုထိုက်တယ်
- Tags ဖြင့် runner ကို job နဲ့ ချိတ်ဆက်နိုင်တယ်

---

**နောက်အခန်း**: [Artifact နှင့် Cache →](./06-artifacts-cache.md)
