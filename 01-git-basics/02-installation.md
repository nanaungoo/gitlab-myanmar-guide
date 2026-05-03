# Git ထည့်သွင်းခြင်း

## 📌 အကျဉ်းချုပ်

Git ကို သင့် computer ထဲ ထည့်သွင်းပုံကို အဆင့်ဆင့် ရှင်းပြပါမယ်။

---

## 🪟 Windows မှာ ထည့်သွင်းခြင်း

### နည်းလမ်း ၁ — Git for Windows (အကြံပြု)

1. https://git-scm.com/download/win သို့ သွားပါ
2. Download ခလုတ်ကို နှိပ်ပါ
3. Installer ကို run ပါ
4. Default settings ကို လက်ခံပြီး **Next** နှိပ်ပါ
5. ထည့်သွင်းပြီးပါက **Git Bash** ကို သုံးနိုင်ပါပြီ

### နည်းလမ်း ၂ — winget ဖြင့်

```powershell
winget install --id Git.Git -e --source winget
```

### နည်းလမ်း ၃ — Chocolatey ဖြင့်

```powershell
choco install git
```

---

## 🍎 macOS မှာ ထည့်သွင်းခြင်း

### နည်းလမ်း ၁ — Xcode Command Line Tools

Terminal ဖွင့်ပြီး:

```bash
xcode-select --install
```

ပြတ်လပ်တဲ့ dialog box ပေါ်လာရင် **Install** နှိပ်ပါ။

### နည်းလမ်း ၂ — Homebrew ဖြင့်

```bash
# Homebrew ထည့်သွင်းပြီးသား ဖြစ်ရပါမယ်
brew install git
```

### နည်းလမ်း ၃ — Git installer ဖြင့်

https://git-scm.com/download/mac မှ download လုပ်ပါ။

---

## 🐧 Linux မှာ ထည့်သွင်းခြင်း

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install git
```

### Fedora

```bash
sudo dnf install git
```

### CentOS / RHEL

```bash
sudo yum install git
```

### Arch Linux

```bash
sudo pacman -S git
```

---

## ✅ ထည့်သွင်းပြီး စစ်ဆေးခြင်း

ထည့်သွင်းပြီးရင် Terminal (သို့) Git Bash ဖွင့်ပြီး:

```bash
git --version
```

ထွက်လာသင့်တဲ့ ရလဒ်:

```
git version 2.44.0
```

> **မှတ်ချက်**: ဂဏန်းက ကွဲပြားနိုင်ပါတယ်။ 2.0 အထက် ဖြစ်ရင် ရပါပြီ။

---

## ⚙️ ပထမဆုံး Configuration

Git ထည့်သွင်းပြီးရင် သင့်အမည်နဲ့ email ကို သတ်မှတ်ပေးရပါမယ်။

### အမည် သတ်မှတ်ခြင်း

```bash
git config --global user.name "သင့်နာမည်"
```

ဥပမာ:

```bash
git config --global user.name "Aung Aung"
```

### Email သတ်မှတ်ခြင်း

```bash
git config --global user.email "your-email@example.com"
```

> ⚠️ **အရေးကြီး**: GitLab မှာ သုံးတဲ့ email ကိုပဲ သုံးပါ။ ဒါမှ commit history မှာ သင့် account နဲ့ ချိတ်ဆက်ပေးပါမယ်။

### Default branch name သတ်မှတ်ခြင်း

```bash
git config --global init.defaultBranch main
```

### Editor သတ်မှတ်ခြင်း (ရွေးချယ်နိုင်)

```bash
# VS Code သုံးလိုပါက
git config --global core.editor "code --wait"

# Vim သုံးလိုပါက
git config --global core.editor "vim"

# Nano သုံးလိုပါက
git config --global core.editor "nano"
```

---

## 🔍 Configuration စစ်ဆေးခြင်း

```bash
# configuration အားလုံး ကြည့်ရန်
git config --list

# တစ်ခုချင်းစီ ကြည့်ရန်
git config user.name
git config user.email
```

---

## 📁 Configuration Levels

Git မှာ configuration level ၃ ခု ရှိပါတယ်:

| Level | Flag | သက်ရောက်မှု | ဖိုင်နေရာ |
|-------|------|------------|----------|
| **System** | `--system` | computer ပေါ်က user အားလုံး | `/etc/gitconfig` |
| **Global** | `--global` | သင့် user account တစ်ခုလုံး | `~/.gitconfig` |
| **Local** | `--local` | repository တစ်ခုတည်း | `.git/config` |

```bash
# ဥပမာ — local config ပြင်ဆင်ခြင်း
git config --local user.name "Project Specific Name"
```

---

## 🧪 စမ်းကြည့်ပါ

Terminal ဖွင့်ပြီး အောက်ပါ command တွေ run ကြည့်ပါ:

```bash
# 1. Git version စစ်ဆေး
git --version

# 2. Configuration စစ်ဆေး
git config --list

# 3. Help ကြည့်ရန်
git help config
```

---

## 📝 အနှစ်ချုပ်

- OS အလိုက် Git ထည့်သွင်းပုံ ကွဲပြားတယ်
- ထည့်သွင်းပြီးရင် `user.name` နဲ့ `user.email` သတ်မှတ်ပေးရတယ်
- `--global` flag က configuration ကို သင့် account တစ်ခုလုံး သက်ရောက်စေတယ်
- `git config --list` နဲ့ configuration အားလုံး ကြည့်နိုင်တယ်

---

**နောက်အခန်း**: [Git အမိန့်ပေး အခြေခံများ →](./03-basic-commands.md)
