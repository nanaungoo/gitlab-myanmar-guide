# Merge Request ဖန်တီးခြင်း

## 📌 အကျဉ်းချုပ်

**Merge Request (MR)** ဆိုတာ GitLab ရဲ့ code review tool ဖြစ်ပါတယ်။ Feature branch က ပြီးသွားရင် main branch ထဲ merge လုပ်ရန် MR ဖန်တီးပါတယ်။ (GitHub မှာ Pull Request လို့ ခေါ်ပါတယ်)

---

## 🆕 Merge Request ဖန်တီးခြင်း

### နည်းလမ်း ၁ — Push ပြီးနောက်

```bash
# Feature branch push လုပ်ပြီး
git push -u origin feature/user-login
```

Terminal ထဲမှာ MR link ပေါ်ပါလိမ့်မယ်။ Link ကို click လုပ်ပြီး MR ဖန်တီးနိုင်ပါတယ်။

### နည်းလမ်း ၂ — GitLab UI မှာ

1. Project > Merge Requests > **New merge request**
2. Source branch ရွေးပါ (ဥပမာ: `feature/user-login`)
3. Target branch ရွေးပါ (ဥပမာ: `main`)
4. **Compare branches and continue** နှိပ်ပါ

### နည်းလမ်း ၃ — Quick Action

MR description ထဲမှာ:
```
/assign @reviewer
/label ~"type::feature"
/milestone %"Sprint 1"
```

---

## 📝 MR Form ဖြည့်ခြင်း

| အချက်အလက် | ဖြည့်ရန် |
|------------|---------|
| **Title** | MR ခေါင်းစဉ် |
| **Description** | ပြောင်းလဲမှု အသေးစိတ် |
| **Assignees** | Code reviewer |
| **Reviewers** | Reviewer များ |
| **Labels** | Label များ |
| **Milestone** | Milestone |
| **Delete source branch** | Merge ပြီးရင် branch ဖျက်မလား |
| **Squash commits** | Commit တွေ ပေါင်းမလား |

---

## 📋 MR Description Template

```markdown
## ဘာကြောင့် ပြောင်းလဲတာလဲ?

## ဘာတွေ ပြောင်းလဲထားလဲ?

## ဘယ်လို စစ်ဆေးမလဲ?

## Screenshot (UI ပြောင်းလဲမှု ရှိရင်)

## Checklist
- [ ] Code စစ်ဆေးပြီး
- [ ] Test ရေးပြီး
- [ ] Documentation ထပ်ဖြည့်ပြီး
```

---

## 📊 MR Status

| Status | ရှင်းလင်းချက် |
|--------|-------------|
| **Open** | Review လုပ်နေဆဲ |
| **Merged** | Main branch ထဲ ပေါင်းပြီး |
| **Closed** | ပိတ်ထားပါတယ် |

---

## 🔄 MR Workflow

```
1. Feature branch မှာ ကုဒ်ရေး
      ↓
2. Push + MR ဖန်တီး
      ↓
3. Code Review
      ↓
4. CI/CD Pipeline run
      ↓
5. Approval ရယူ
      ↓
6. Merge လုပ်
      ↓
7. Source branch ဖျက် (optional)
```

---

## 📝 အနှစ်ချုပ်

- MR က code review workflow ရဲ့ အဓိက ကိရိယာ
- Push ပြီးရင် Terminal က link ကနေ ဖန်တီးနိုင်တယ်
- Description မှာ ပြောင်းလဲမှု အသေးစိတ် ရေးသင့်တယ်
- Reviewer တွေ သတ်မှတ်ပြီး code review လုပ်နိုင်တယ်

---

**နောက်အခန်း**: [Code Review လုပ်ခြင်း →](./02-code-review.md)
