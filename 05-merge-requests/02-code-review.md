# Code Review လုပ်ခြင်း

## 📌 အကျဉ်းချုပ်

**Code Review** ဆိုတာ တခြား developer ရဲ့ ကုဒ်ကို စစ်ဆေးပြီး feedback ပေးခြင်း ဖြစ်ပါတယ်။ ကုဒ်အရည်အသွေး တိုးတက်စေပြီး bug တွေကို ဖမ်းမိစေပါတယ်။

---

## 🔍 Code Review ဘာကြောင့် အရေးကြီးလဲ?

| အကျိုးကျေးဇူး | ရှင်းလင်းချက် |
|-------------|-------------|
| 🐛 Bug ဖမ်းမိခြင်း | ကိုယ် မမြင်မိတဲ့ bug တွေကို တခြားသူက မြင်နိုင်တယ် |
| 📚 ဗဟုသုတ မျှဝေခြင်း | Team ထဲမှာ knowledge sharing ဖြစ်တယ် |
| 📏 ကုဒ် စံနှုန်း | Consistent coding style ထိန်းသိမ်းနိုင်တယ် |
| 🎓 လေ့လာခြင်း | Junior developer တွေ ပိုမြန်မြန် သင်ယူနိုင်တယ် |

---

## 📝 MR ကို Review လုပ်ခြင်း

### အဆင့် ၁ — MR ဖွင့်ပါ

Project > Merge Requests > Review လုပ်မယ့် MR ကို click လုပ်ပါ

### အဆင့် ၂ — Changes tab ကြည့်ပါ

**Changes** tab မှာ ပြောင်းလဲထားတဲ့ ဖိုင်တွေ အားလုံး ပြပေးပါတယ်။

### အဆင့် ၃ — Comment ရေးပါ

#### Inline Comment

1. ကုဒ် line ဘေးမှာ **+** ခလုတ် click လုပ်ပါ
2. Comment ရေးပါ
3. **Start a review** (သို့) **Add comment now** နှိပ်ပါ

#### General Comment

MR page ထဲမှာ comment box မှာ ရေးပါ

---

## 💬 Comment အမျိုးအစားများ

### Suggestion

```suggestion
const result = calculateTotal(price, quantity);
```

GitLab က code suggestion block ပေးပါတယ်။ Reviewer က တိုက်ရိုက် apply လုပ်နိုင်ပါတယ်။

### Comment Types

| Type | ရှင်းလင်းချက် |
|------|-------------|
| 💡 **Suggestion** | ပြင်ဆင်ချင်တဲ့ ကုဒ် |
| ❓ **Question** | မေးခွန်း |
| ⚠️ **Warning** | သတိပေးချက် |
| 🎉 **Praise** | ကောင်းတဲ့ အချက် |

---

## ✅ Review ပြီးမြောက်ခြင်း

Review ပြီးရင်:

1. **Submit review** နှိပ်ပါ
2. Review အမျိုးအစား ရွေးပါ:

| Option | ရှင်းလင်းချက် |
|--------|-------------|
| **Comment** | Comment ရုံ |
| **Approve** | လက်ခံတယ် |
| **Request changes** | ပြင်ဆင်ရန် တောင်းဆိုတယ် |

---

## 📋 Code Review Checklist

```
- [ ] ကုဒ် အလုပ်လုပ်ပုံ မှန်မမှန်
- [ ] Edge cases စစ်ဆေးပြီးလား
- [ ] Error handling ရှိမရှိ
- [ ] Security issue ရှိမရှိ
- [ ] Performance issue ရှိမရှိ
- [ ] Code style consistent ဖြစ်မဖြစ်
- [ ] Test ရေးထားလား
- [ ] Documentation ထပ်ဖြည့်ရမလား
```

---

## 📝 အနှစ်ချုပ်

- Code Review က ကုဒ်အရည်အသွေး တိုးတက်စေတယ်
- MR ရဲ့ Changes tab မှာ inline comment ရေးနိုင်တယ်
- Suggestion block ဖြင့် ပြင်ဆင်ချက် ပေးနိုင်တယ်
- Approve / Request changes ဖြင့် review decision ပေးနိုင်တယ်

---

**နောက်အခန်း**: [Approval Rules →](./03-approval-rules.md)
