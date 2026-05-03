# GitLab API

## 📌 အကျဉ်းချုပ်

**GitLab API** ဆိုတာ GitLab ရဲ့ feature တွေကို program ဖြင့် ထိန်းချုပ်နိုင်တဲ့ REST API ဖြစ်ပါတယ်။

---

## 🔑 Authentication

### Personal Access Token

1. Settings > Access Tokens
2. Token အမည် ထည့်ပါ
3. Scope ရွေးပါ (`api`, `read_api`, `read_repository`)
4. **Create personal access token** နှိပ်ပါ
5. Token ကို သိမ်းထားပါ (ပြန်မပြပါ)

### API ခေါ်သုံးခြင်း

```bash
# Personal Access Token ဖြင့်
curl --header "PRIVATE-TOKEN: your-token" \
  "https://gitlab.com/api/v4/projects"

# OAuth2 Bearer Token ဖြင့်
curl --header "Authorization: Bearer your-token" \
  "https://gitlab.com/api/v4/projects"
```

---

## 📋 အသုံးများတဲ့ API Endpoints

### Projects

```bash
# Project အားလုံး ကြည့်ရန်
GET /api/v4/projects

# Project တစ်ခု ကြည့်ရန်
GET /api/v4/projects/:id

# Project ဖန်တီးရန်
POST /api/v4/projects
```

### Issues

```bash
# Project issues ကြည့်ရန်
GET /api/v4/projects/:id/issues

# Issue ဖန်တီးရန်
POST /api/v4/projects/:id/issues
```

### Merge Requests

```bash
# MR များ ကြည့်ရန်
GET /api/v4/projects/:id/merge_requests

# MR ဖန်တီးရန်
POST /api/v4/projects/:id/merge_requests
```

### Commits

```bash
# Commit history ကြည့်ရန်
GET /api/v4/projects/:id/repository/commits

# File content ကြည့်ရန်
GET /api/v4/projects/:id/repository/files/:file_path/raw
```

---

## 🐍 Python ဖြင့် သုံးခြင်း

```python
import requests

GITLAB_URL = "https://gitlab.com"
TOKEN = "your-token"

headers = {"PRIVATE-TOKEN": TOKEN}

# Project များ ကြည့်ရန်
response = requests.get(
    f"{GITLAB_URL}/api/v4/projects",
    headers=headers
)

for project in response.json():
    print(project["name"])
```

### python-gitlab library

```bash
pip install python-gitlab
```

```python
import gitlab

gl = gitlab.Gitlab('https://gitlab.com', private_token='your-token')

# Project များ
projects = gl.projects.list()
for project in projects:
    print(project.name)

# Issue ဖန်တီး
project = gl.projects.get('username/project')
issue = project.issues.create({
    'title': 'Bug report',
    'description': 'Something is wrong'
})
```

---

## 📊 Rate Limiting

| Plan | Rate Limit |
|------|-----------|
| Free | 10 requests/second |
| Premium | 300 requests/second |
| Ultimate | 600 requests/second |

---

## 📝 အနှစ်ချုပ်

- GitLab API က REST API ဖြစ်တယ်
- Personal Access Token ဖြင့် authenticate လုပ်နိုင်တယ်
- Project, Issue, MR, Commit စသည်တို့ကို manage လုပ်နိုင်တယ်
- Python, JavaScript, curl ဖြင့် ခေါ်သုံးနိုင်တယ်

---

**နောက်အခန်း**: [Container Registry →](./04-container-registry.md)
