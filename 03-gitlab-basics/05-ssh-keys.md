# SSH Key ထည့်သွင်းခြင်း

## 📌 အကျဉ်းချုပ်

**SSH Key** ဆိုတာ GitLab နဲ့ secure ချိတ်ဆက်ရန် သုံးတဲ့ encryption key ဖြစ်ပါတယ်။ Password ထပ်ထည့်စရာ မလိုတော့ပါ။

---

## 🔐 SSH Key ဖန်တီးခြင်း

### အဆင့် ၁ — Terminal ဖွင့်ပါ

### အဆင့် ၂ — SSH Key pair ဖန်တီးပါ

```bash
# Ed25519 (အကြံပြု — ပိုလုံခြုံ)
ssh-keygen -t ed25519 -C "your-email@example.com"

# RSA (ဟောင်းတဲ့ system တွေအတွက်)
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
```

### အဆင့် ၃ — Prompt များ ဖြေပါ

```
Enter file in which to save the key (/home/user/.ssh/id_ed25519): [Enter နှိပ်ပါ]
Enter passphrase (empty for no passphrase): [Enter နှိပ်ပါ သို့မဟုတ် passphrase ထည့်ပါ]
Enter same passphrase again: [ထပ်ရိုက်ပါ]
```

---

## 📋 Public Key ကူးယူခြင်း

```bash
# macOS
pbcopy < ~/.ssh/id_ed25519.pub

# Linux (xclip)
cat ~/.ssh/id_ed25519.pub | xclip -selection clipboard

# Linux (xsel)
cat ~/.ssh/id_ed25519.pub | xsel --clipboard

# Windows (Git Bash)
clip < ~/.ssh/id_ed25519.pub

# ဘယ် OS မဆို — ရိုးရိုး ကြည့်ပြီး ကူးယူပါ
cat ~/.ssh/id_ed25519.pub
```

ထွက်လာတဲ့ key က ဒီလို ဖြစ်ပါတယ်:
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... your-email@example.com
```

---

## 🔧 GitLab မှာ SSH Key ထည့်ခြင်း

1. GitLab ထဲ ဝင်ပါ
2. ဘယ်ညာ ထိပ်က Avatar > **Preferences** နှိပ်ပါ
3. ဘယ်ဘက် sidebar > **SSH Keys** နှိပ်ပါ
4. Key ကို paste လုပ်ပါ
5. **Title** ထည့်ပါ (ဥပမာ: "My Laptop", "Work Computer")
6. **Expires at** — ရက်စွဲ သတ်မှတ်နိုင် (optional)
7. **Add key** နှိပ်ပါ

---

## ✅ SSH Connection စစ်ဆေးခြင်း

```bash
ssh -T git@gitlab.com
```

အောက်ပါ စာသား ပေါ်လာရင် အဆင်ပြေပါပြီ:
```
Welcome to GitLab, @username!
```

---

## 🔧 SSH Config ဖိုင်

SSH config ဖိုင်ဖြင့် ပိုပြီး အဆင်ပြေအောင် လုပ်နိုင်ပါတယ်:

```bash
# ~/.ssh/config ဖိုင် ဖန်တီးပါ
Host gitlab.com
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

---

## 🛠️ ပြဿနာ ဖြေရှင်းခြင်း

### Permission denied (publickey)

```bash
# SSH agent စစ်ဆေးပါ
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# ထပ်စစ်ဆေးပါ
ssh -T git@gitlab.com
```

### Key ကို ဘယ်မှာ ရှိလဲ စစ်ဆေးရန်

```bash
ls -la ~/.ssh/
```

---

## 📝 အနှစ်ချုပ်

- SSH key က GitLab နဲ့ secure ချိတ်ဆက်ပေးတယ်
- `ssh-keygen -t ed25519` ဖြင့် ဖန်တီးနိုင်တယ်
- Public key ကို GitLab Settings > SSH Keys ထဲ ထည့်ပါ
- `ssh -T git@gitlab.com` ဖြင့် connection စစ်ဆေးနိုင်တယ်

---

**နောက်အခန်း**: [Issue ဖန်တီးခြင်း →](../04-project-management/01-issues.md)
