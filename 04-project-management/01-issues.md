# Issue ဖန်တီးခြင်း

## 📌 အကျဉ်းချုပ်

**Issue** ဆိုတာ ပရောဂျက်ထဲမှာ လုပ်ဆောင်ရမယ့် အလုပ်၊ bug၊ feature request တွေကို ခြေရာခံတဲ့ ကိရိယာ ဖြစ်ပါတယ်။

---

## 🆕 Issue ဖန်တီးခြင်း

### အဆင့် ၁ — Issue Board ဖွင့်ပါ

Project > Issues > **New issue** နှိပ်ပါ

### အဆင့် ၂ — Issue အချက်အလက် ဖြည့်ပါ

| အချက်အလက် | ဖြည့်ရန် |
|------------|---------|
| **Title** | အကျဉ်းချုပ် ခေါင်းစဉ် |
| **Description** | အသေးစိတ် ဖော်ပြချက် |
| **Assignees** | တာဝန်ခံ |
| **Labels** | tag များ |
| **Milestone** | ရည်မှန်းချက် |
| **Due date** | နောက်ဆုံးရက် |
| **Priority** | ဦးစားပေးမှု |

### အဆင့် ၃ — **Create issue** နှိပ်ပါ

---

## 📝 Issue Description Tips

### Markdown သုံးခြင်း

```markdown
## ပြဿနာ
Login button ကို click လုပ်ရင် error ပေါ်တယ်

## မျှော်လင့်ချက်
User login ဝင်နိုင်ရမယ်

## လက်ရှိ အခြေအနေ
Error 500 ပေါ်တယ်

## အဆင့်များ
- [ ] Error log စစ်ဆေး
- [ ] Code ပြင်ဆင်
- [ ] Test run
```

### Template သုံးခြင်း

Project > Settings > General > **Default issue template** မှာ template သတ်မှတ်နိုင်ပါတယ်။

---

## 🔗 Issue ချိတ်ဆက်ခြင်း

### Commit မှာ Issue ချိတ်ဆက်ခြင်း

```bash
# Issue #123 ကို ဖြေရှင်းကြောင်း commit
git commit -m "Fix login error

Closes #123"
```

### Merge Request မှာ ချိတ်ဆက်ခြင်း

MR description ထဲမှာ:
```
Closes #123
Fixes #456
```

Merge ပြီးရင် issue အလိုအလျောက် ပိတ်ပါတယ်။

---

## 🏷️ Issue အမျိုးအစားများ

| အမျိုးအစား | ရှင်းလင်းချက် |
|-----------|-------------|
| 🐛 **Bug** | ပြဿနာ / Error |
| ✨ **Feature** | Feature အသစ် |
| 📝 **Task** | လုပ်ဆောင်ရမယ့် အလုပ် |
| 📚 **Documentation** | စာရွက်စာတမ်း |
| 🔧 **Maintenance** | ပြုပြင်ထိန်းသိမ်းမှု |

---

## 📊 Issue Board

Issue Board က Kanban-style board ဖြစ်ပြီး issue တွေကို အခြေအနေအလိုက် စီမံနိုင်ပါတယ်။

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   To Do      │  │ In Progress │  │    Done      │
│              │  │              │  │              │
│ Issue #1     │  │ Issue #3     │  │ Issue #5     │
│ Issue #2     │  │ Issue #4     │  │ Issue #6     │
└─────────────┘  └─────────────┘  └─────────────┘
```

---

## 📝 အနှစ်ချုပ်

- Issue က အလုပ်/Bug/Feature ခြေရာခံရန် ကိရိယာ
- Markdown ဖြင့် description ရေးနိုင်တယ်
- Commit/MR မှာ `Closes #123` ဖြင့် ချိတ်ဆက်နိုင်တယ်
- Issue Board ဖြင့် visual စီမံနိုင်တယ်

---

**နောက်အခန်း**: [Board များ →](./02-boards.md)
