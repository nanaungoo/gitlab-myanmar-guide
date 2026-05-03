# Approval Rules

## 📌 အကျဉ်းချုပ်

**Approval Rules** ဆိုတာ Merge Request ကို merge လုပ်ခင် ဘယ်သူတွေ approve လုပ်ရမလဲ သတ်မှတ်တဲ့ စည်းမျဉ်းများ ဖြစ်ပါတယ်။

---

## ⚙️ Approval Rules သတ်မှတ်ခြင်း

### Project-level Rules

1. Settings > Merge Requests > **Approval rules**
2. **Add approval rule** နှိပ်ပါ
3. အချက်အလက် ဖြည့်ပါ:

| အချက်အလက် | ဖြည့်ရန် |
|------------|---------|
| **Rule name** | စည်းမျဉ်း အမည် |
| **Approvals required** | အနည်းဆုံး approve အရေအတွက် |
| **Eligible approvers** | Approve လုပ်နိုင်သူများ |

### Branch-level Rules (Premium)

Settings > Merge Requests > **Approval rules** > **Add approval rule**

Branch pattern သတ်မှတ်နိုင်ပါတယ်:
- `main` — main branch အတွက်သာ
- `release/*` — release branch အားလုံး

---

## 📋 ဥပမာ Rules

### အခြေခံ Rule

```
Rule: "Code Review"
Approvals required: 1
Approvers: @senior-dev
```

### တင်းကျပ်တဲ့ Rule

```
Rule: "Security Review"
Approvals required: 2
Approvers: @security-team
Branch: main
```

---

## 🔒 Merge မလုပ်မီ လိုအပ်ချက်များ

| လိုအပ်ချက် | ရှင်းလင်းချက် |
|-----------|-------------|
| ✅ Approval | သတ်မှတ်ထားတဲ့ အရေအတွက် approve |
| ✅ Pipeline | CI/CD pipeline အောင်မြင်ရမယ် |
| ✅ Thread resolution | Comment thread အားလုံး ဖြေရှင်းပြီး |
| ✅ Conflict-free | Conflict မရှိရ |

---

## 📝 အနှစ်ချုပ်

- Approval Rules က code quality ထိန်းသိမ်းပေးတယ်
- Project-level နှင့် branch-level rules သတ်မှတ်နိုင်တယ်
- Minimum approval count သတ်မှတ်နိုင်တယ်
- Merge မလုပ်မီ pipeline/threads ပြီးမြောက်ရမယ်

---

**နောက်အခန်း**: [Merge Strategies →](./04-merge-strategies.md)
