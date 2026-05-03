# Merge Strategies

## 📌 အကျဉ်းချုပ်

GitLab မှာ MR merge လုပ်တဲ့အခါ strategy အမျိုးမျိုး ရွေးချယ်နိုင်ပါတယ်။

---

## 🔀 Merge Strategy အမျိုးအစားများ

### 1. Merge Commit (default)

Feature branch ရဲ့ commit အားလုံးကို ထိန်းသိမ်းပြီး merge commit အသစ် ဖန်တီးပါတယ်။

```
main:    A ── B ── E ── F (merge commit)
              \       /
feature:        C ── D
```

**Settings**: Settings > Merge Requests > **Merge commit**

### 2. Squash Commits

Feature branch ရဲ့ commit အားလုံးကို commit တစ်ခုတည်းအဖြစ် ပေါင်းပါတယ်။

```
main:    A ── B ── E ── C' (squashed commit)
```

**Settings**: Settings > Merge Requests > **Squash commits**

### 3. Fast-forward Merge

Merge commit မဖန်တီးဘဲ linear history ထိန်းသိမ်းပါတယ်။

```
main:    A ── B ── C ── D
```

**Settings**: Settings > Merge Requests > **Fast-forward**

---

## 🆚 Strategy နှိုင်းယှဉ်ခြင်း

| Strategy | History | Merge Commit | သုံးရတာ |
|----------|---------|-------------|---------|
| **Merge Commit** | ပြည့်ဝ | ✅ ရှိ | အလွယ်ဆုံး |
| **Squash** | သပ်ရပ် | ❌ မရှိ | အလယ်အလတ် |
| **Fast-forward** | Linear | ❌ မရှိ | ပိုတင်းကျပ် |

---

## 📋 ဘယ်အခါ ဘယ် Strategy သုံးမလဲ?

| အခြေအနေ | အကြံပြု Strategy |
|---------|---------------|
| အစပိုင်း team | Merge Commit |
| History သပ်ရပ်ချင်ရင် | Squash |
| Linear history လိုချင်ရင် | Fast-forward |
| Open source project | Squash |

---

## ⚙️ Settings ပြင်ဆင်ခြင်း

1. Settings > Merge Requests
2. **Merge method** dropdown မှ ရွေးပါ
3. **Squash commits** checkbox စစ်ဆေးပါ
4. **Save changes** နှိပ်ပါ

---

## 📝 အနှစ်ချုပ်

- Merge Commit — ရိုးရှင်းပြီး history ပြည့်ဝ
- Squash — history သပ်ရပ်စေ
- Fast-forward — linear history ထိန်းသိမ်း
- Project အလိုက် သင့်တော်တဲ့ strategy ရွေးချယ်ပါ

---

**နောက်အခန်း**: [CI/CD မိတ်ဆက် →](../06-ci-cd/01-introduction.md)
