# Self-hosted GitLab

## 📌 အကျဉ်းချုပ်

**Self-hosted GitLab** ဆိုတာ ကိုယ်ပိုင် server မှာ GitLab ထည့်သွင်း အသုံးပြုခြင်း ဖြစ်ပါတယ်။ ဒေတာ ထိန်းချုပ်မှု ပိုများပြီး အဖွဲ့အစည်း လိုအပ်ချက်အလိုက် customize လုပ်နိုင်ပါတယ်။

---

## 🖥️ လိုအပ်ချက်များ

### Hardware (အနည်းဆုံး)

| Component | အနည်းဆုံး | အကြံပြု |
|-----------|----------|--------|
| **CPU** | 4 cores | 8 cores |
| **RAM** | 4 GB | 16 GB |
| **Storage** | 50 GB | 200 GB+ |

### Software

- Ubuntu 20.04/22.04 LTS (သို့) CentOS 7+
- Docker (optional)
- Domain name + SSL certificate

---

## 🐧 Ubuntu မှာ ထည့်သွင်းခြင်း

### အဆင့် ၁ — Dependencies

```bash
sudo apt update
sudo apt install -y curl openssh-server ca-certificates tzdata perl
```

### အဆင့် ၂ — GitLab Repository ထည့်ခြင်း

```bash
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/script.deb.sh | sudo bash
```

### အဆင့် ၃ — GitLab Install

```bash
sudo EXTERNAL_URL="https://your-domain.com" apt install gitlab-ee
```

### အဆင့် ၄ — Initial Password သတ်မှတ်ခြင်း

```bash
sudo cat /etc/gitlab/initial_root_password
```

> ⚠️ Password ကို 24 နာရီအတွင်း ပြောင်းပါ။

---

## 🐳 Docker ဖြင့် ထည့်သွင်းခြင်း

```yaml
# docker-compose.yml
version: '3.6'
services:
  web:
    image: 'gitlab/gitlab-ee:latest'
    restart: always
    hostname: 'your-domain.com'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'https://your-domain.com'
        nginx['ssl_certificate'] = "/etc/gitlab/ssl/cert.pem"
        nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/key.pem"
    ports:
      - '80:80'
      - '443:443'
      - '22:22'
    volumes:
      - '/srv/gitlab/config:/etc/gitlab'
      - '/srv/gitlab/logs:/var/log/gitlab'
      - '/srv/gitlab/data:/var/opt/gitlab'
```

```bash
docker-compose up -d
```

---

## ⚙️ Configuration

### /etc/gitlab/gitlab.rb

```ruby
# External URL
external_url 'https://your-domain.com'

# Email
gitlab_rails['gitlab_email_from'] = 'gitlab@your-domain.com'

# SMTP
gitlab_rails['smtp_enable'] = true
gitlab_rails['smtp_address'] = "smtp.gmail.com"
gitlab_rails['smtp_port'] = 587
gitlab_rails['smtp_user_name'] = "your-email@gmail.com"
gitlab_rails['smtp_password'] = "your-password"
gitlab_rails['smtp_domain'] = "smtp.gmail.com"
gitlab_rails['smtp_authentication'] = "login"
gitlab_rails['smtp_enable_starttls_auto'] = true

# Backup
gitlab_rails['backup_keep_time'] = 604800  # 7 days
```

### Configuration ပြင်ဆင်ပြီးရင်

```bash
sudo gitlab-ctl reconfigure
```

---

## 🔄 Backup နှင့် Restore

### Backup လုပ်ခြင်း

```bash
# Manual backup
sudo gitlab-backup create

# Backup ဖိုင်နေရာ
# /var/opt/gitlab/backups/
```

### Restore လုပ်ခြင်း

```bash
# Backup file ကို copy
sudo cp backup_file.tar /var/opt/gitlab/backups/

# Restore
sudo gitlab-backup restore BACKUP=backup_file
```

### Automatic Backup (Cron)

```bash
# နေ့စဉ် ည ၂ နာရီမှာ backup
0 2 * * * /opt/gitlab/bin/gitlab-backup create CRON=1
```

---

## 🔧 Management Commands

```bash
# GitLab status
sudo gitlab-ctl status

# Start/Stop/Restart
sudo gitlab-ctl start
sudo gitlab-ctl stop
sudo gitlab-ctl restart

# Reconfigure
sudo gitlab-ctl reconfigure

# Logs ကြည့်ရန်
sudo gitlab-ctl tail

# Version စစ်ဆေး
sudo gitlab-rake gitlab:env:info
```

---

## ⬆️ Update

```bash
# Package update
sudo apt update
sudo apt install gitlab-ee

# Reconfigure
sudo gitlab-ctl reconfigure
```

---

## 📝 အနှစ်ချုပ်

- Self-hosted GitLab က ဒေတာ ထိန်းချုပ်မှု ပိုပေးတယ်
- Ubuntu သို့မဟုတ် Docker ဖြင့် ထည့်သွင်းနိုင်တယ်
- Backup/Restore ပုံမှန် လုပ်သင့်တယ်
- `gitlab-ctl` command ဖြင့် စီမံခန့်ခွဲနိုင်တယ်

---

**နောက်အခန်း**: [Security Features →](./07-security-features.md)
