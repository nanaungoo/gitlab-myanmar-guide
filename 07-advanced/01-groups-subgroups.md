# Groups နှင့် Subgroups

## 📌 အကျဉ်းချုပ်

**Group** ဆိုတာ project အများအပြားကို စုစည်းထားတဲ့ container ဖြစ်ပါတယ်။ **Subgroup** က group ထဲက ထပ်ခွဲထားတဲ့ group ဖြစ်ပါတယ်။

---

## 📁 Group ဖန်တီးခြင်း

1. ဘယ်ညာ ထိပ်က **+** > **New group** နှိပ်ပါ
2. အချက်အလက် ဖြည့်ပါ:

| အချက်အလက် | ဖြည့်ရန် |
|------------|---------|
| **Group name** | Group အမည် |
| **Group URL** | URL slug |
| **Visibility** | Private / Internal / Public |
| **Description** | ရှင်းလင်းချက် |

3. **Create group** နှိပ်ပါ

---

## 📂 Subgroup ဖန်တီးခြင်း

1. Group page ထဲ ဝင်ပါ
2. **New subgroup** နှိပ်ပါ
3. Subgroup အချက်အလက် ဖြည့်ပါ

### Subgroup Structure

```
Group: my-company
├── Subgroup: backend
│   ├── Project: api
│   └── Project: database
├── Subgroup: frontend
│   ├── Project: web-app
│   └── Project: mobile-app
└── Subgroup: devops
    ├── Project: infrastructure
    └── Project: monitoring
```

---

## 👥 Group Members

### Member Roles

| Role | စွမ်းဆောင်ရည် |
|------|-------------|
| **Guest** | Issue comment ရေးနိုင် |
| **Reporter** | ကြည့်ရှု + download |
| **Developer** | ကုဒ်ရေး + push |
| **Maintainer** | Project settings ပြင်နိုင် |
| **Owner** | Group settings ပြင်နိုင် |

### Member ထည့်ခြင်း

1. Group > Members > **Invite members**
2. Email / Username ရိုက်ထည့်ပါ
3. Role ရွေးပါ
4. **Invite** နှိပ်ပါ

---

## ⚙️ Group Settings

### Shared Settings

Group ထဲက project အားလုံးအတွက်:
- CI/CD variables
- Push rules
- Merge request approvals

### Group-level Features

- Epics (Premium)
- Wikis
- Issue boards

---

## 📝 အနှစ်ချုပ်

- Group က project အများအပြား စုစည်းထားတာ
- Subgroup ဖြင့် hierarchical structure ဖန်တီးနိုင်တယ်
- Member roles ဖြင့် access control လုပ်နိုင်တယ်
- Group-level settings ဖြင့် shared configuration သတ်မှတ်နိုင်တယ်

---

**နောက်အခန်း**: [Permissions နှင့် Roles →](./02-permissions-roles.md)
