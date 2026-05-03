# Label များ

## 📌 အကျဉ်းချုပ်

**Label** ဆိုတာ Issue နှင့် Merge Request တွေကို အမျိုးအစားခွဲခြားရန် tag များ ဖြစ်ပါတယ်။

---

## 🏷️ Label ဖန်တီးခြင်း

1. Project > Settings > Labels
2. **New label** နှိပ်ပါ
3. အချက်အလက် ဖြည့်ပါ:

| အချက်အလက် | ဖြည့်ရန် |
|------------|---------|
| **Title** | Label အမည် |
| **Description** | ရှင်းလင်းချက် (optional) |
| **Color** | အရောင် |

4. **Create label** နှိပ်ပါ

---

## 📋 အကြံပြု Label များ

### အမျိုးအစား (Type)

| Label | အရောင် | ရှင်းလင်းချက် |
|-------|--------|-------------|
| 🐛 `type::bug` | အနီ | Bug ပြဿနာ |
| ✨ `type::feature` | အပြာ | Feature အသစ် |
| 📝 `type::docs` | အစိမ်း | Documentation |
| 🔧 `type::maintenance` | အဝါ | ပြုပြင်ထိန်းသိမ်းမှု |

### ဦးစားပေး (Priority)

| Label | အရောင် |
|-------|--------|
| 🔴 `priority::critical` | အနီ |
| 🟠 `priority::high` | လိမ္မော် |
| 🟡 `priority::medium` | အဝါ |
| 🟢 `priority::low` | အစိမ်း |

### အခြေအနေ (Status)

| Label | အရောင် |
|-------|--------|
| `status::todo` | အပြာ |
| `status::in-progress` | အဝါ |
| `status::review` | လိမ္မော် |
| `status::done` | အစိမ်း |

---

## 🔍 Label ဖြင့် Filter လုပ်ခြင်း

Issue list မှာ label ဖြင့် filter လုပ်နိုင်ပါတယ်:

```
label: "type::bug"
label: "priority::critical"
label: "type::feature" label: "priority::high"
```

---

## 📝 အနှစ်ချုပ်

- Label က Issue/MR တွေကို အမျိုးအစားခွဲခြားပေးတယ်
- Type, Priority, Status အလိုက် label တွေ ဖန်တီးနိုင်တယ်
- Label ဖြင့် filter လုပ်ပြီး ရှာဖွေနိုင်တယ်
- Board list တွေအဖြစ်လည်း သုံးနိုင်တယ်

---

**နောက်အခန်း**: [Epic များ →](./05-epics.md)
