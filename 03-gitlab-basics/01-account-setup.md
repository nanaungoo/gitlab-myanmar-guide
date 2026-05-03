# GitLab အကောင့် ဖွင့်ခြင်း

## 📌 အကျဉ်းချုပ်

GitLab သုံးရန် အကောင့်ဖွင့်ပုံကို အဆင့်ဆင့် ရှင်းပြပါမယ်။

---

## 📝 အကောင့်ဖွင့်ခြင်း

### အဆင့် ၁ — GitLab.com သို့ သွားပါ

https://gitlab.com ကို browser မှာ ဖွင့်ပါ။

### အဆင့် ၂ — Register နှိပ်ပါ

**Register** ခလုတ်ကို နှိပ်ပြီး အောက်ပါ အချက်အလက်များ ဖြည့်ပါ:

| အချက်အလက် | ဖြည့်ရန် |
|------------|---------|
| **First name** | သင့်နာမည် |
| **Last name** | သင့်နောက်ဆုံးနာမည် |
| **Username** | သင့် username (URL မှာ ပေါ်ပါမယ်) |
| **Email** | သင့် email address |
| **Password** | စကားဝှက် အသစ် |

### အဆင့် ၃ — Email Verify

သင့် email ထဲ verification link ပို့ပေးပါမယ်။ Link ကို click လုပ်ပြီး email verify လုပ်ပါ။

### အဆင့် ၄ — Profile ပြင်ဆင်ခြင်း

Settings > Profile ထဲမှာ:

- **Avatar** — ဓာတ်ပုံ ထည့်ပါ
- **Bio** — အကြောင်းအရာ ရေးပါ
- **Timezone** — Asia/Yangon သတ်မှတ်ပါ

---

## 🔑 SSH Key ထည့်သွင်းခြင်း

GitLab နဲ့ secure ချိတ်ဆက်ရန် SSH key လိုအပ်ပါတယ်။

### SSH Key ဖန်တီးခြင်း

```bash
# SSH key ဖန်တီးခြင်း
ssh-keygen -t ed25519 -C "your-email@example.com"

# Enter နှိပ်ပြီး default settings လက်ခံပါ
# Passphrase ထည့်လိုပါက ထည့်ပါ (optional)
```

### Public Key ကူးယူခြင်း

```bash
# macOS
pbcopy < ~/.ssh/id_ed25519.pub

# Linux
cat ~/.ssh/id_ed25519.pub | xclip -selection clipboard

# Windows (Git Bash)
clip < ~/.ssh/id_ed25519.pub

# ဒါမှမဟုတ် ရိုးရိုး ကြည့်ပြီး ကူးယူပါ
cat ~/.ssh/id_ed25519.pub
```

### GitLab မှာ SSH Key ထည့်ခြင်း

1. GitLab > Settings > SSH Keys
2. Public key ကို paste လုပ်ပါ
3. Title ထည့်ပါ (ဥပမာ: "My Laptop")
4. **Add key** နှိပ်ပါ

### SSH Connection စစ်ဆေးခြင်း

```bash
ssh -T git@gitlab.com
```

အောက်ပါ စာသား ပေါ်လာရင် အဆင်ပြေပါပြီ:
```
Welcome to GitLab, @username!
```

---

## 🔐 Two-Factor Authentication (2FA)

လုံခြုံရေး ပိုကောင်းအောင် 2FA ဖွင့်သင့်ပါတယ်။

1. Settings > Account > Two-Factor Authentication
2. Authenticator app (Google Authenticator, Authy) ဖြင့် scan လုပ်ပါ
3. Recovery codes ကို သိမ်းထားပါ

---

## 📝 အနှစ်ချုပ်

- gitlab.com မှာ အခမဲ့ အကောင့်ဖွင့်နိုင်တယ်
- SSH key ထည့်သွင်းခြင်းဖြင့် secure ချိတ်ဆက်နိုင်တယ်
- 2FA ဖွင့်ထားခြင်းဖြင့် လုံခြုံရေး ပိုကောင်းစေတယ်

---

**နောက်အခန်း**: [Project ဖန်တီးခြင်း →](./02-creating-projects.md)
