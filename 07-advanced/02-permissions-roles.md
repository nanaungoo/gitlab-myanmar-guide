# Permissions နှင့် Roles

## 📌 အကျဉ်းချုပ်

GitLab မှာ user တွေရဲ့ access level ကို **Roles** ဖြင့် ထိန်းချုပ်ပါတယ်။

---

## 👤 Role အမျိုးအစားများ

| Role | အဆင့် | စွမ်းဆောင်ရည် |
|------|-------|-------------|
| **Guest** | 10 | Issue/epic comment, wiki ကြည့် |
| **Reporter** | 20 | ကြည့်ရှု, clone, download |
| **Developer** | 30 | Push, merge request, branch |
| **Maintainer** | 40 | Project settings, merge, tag |
| **Owner** | 50 | Group settings, member manage |

---

## 🔐 Permission Matrix

| လုပ်ဆောင်ချက် | Guest | Reporter | Developer | Maintainer | Owner |
|-------------|-------|---------|-----------|-----------|-------|
| Issue ကြည့် | ✅ | ✅ | ✅ | ✅ | ✅ |
| Issue comment | ✅ | ✅ | ✅ | ✅ | ✅ |
| Code ကြည့် | ❌ | ✅ | ✅ | ✅ | ✅ |
| Clone | ❌ | ✅ | ✅ | ✅ | ✅ |
| Push | ❌ | ❌ | ✅ | ✅ | ✅ |
| MR ဖန်တီး | ❌ | ❌ | ✅ | ✅ | ✅ |
| MR merge | ❌ | ❌ | ✅ | ✅ | ✅ |
| Branch manage | ❌ | ❌ | ✅ | ✅ | ✅ |
| Project settings | ❌ | ❌ | ❌ | ✅ | ✅ |
| Member manage | ❌ | ❌ | ❌ | ❌ | ✅ |
| Group delete | ❌ | ❌ | ❌ | ❌ | ✅ |

---

## 🛡️ Protected Branches

Branch ကို ဘယ်သူတွေ push/merge လုပ်နိုင်မလဲ သတ်မှတ်နိုင်ပါတယ်:

1. Settings > Repository > **Protected branches**
2. Branch pattern ထည့်ပါ (`main`, `release/*`)
3. **Allowed to merge** — Maintainer (default)
4. **Allowed to push** — No one (default — MR ဖြင့်သာ)
5. **Protect** နှိပ်ပါ

---

## 🔑 Deploy Keys

Server တွေကနေ repository ဖတ်ရန် read-only SSH key:

1. Settings > Repository > **Deploy keys**
2. **Add deploy key** နှိပ်ပါ
3. Public key paste လုပ်ပါ
4. **Add key** နှိပ်ပါ

---

## 📝 အနှစ်ချုပ်

- Guest, Reporter, Developer, Maintainer, Owner — role 5 မျိုး
- Protected branches ဖြင့် branch access ထိန်းချုပ်နိုင်တယ်
- Deploy keys ဖြင့် server access ပေးနိုင်တယ်
- Least privilege principle လိုက်နာသင့်တယ်

---

**နောက်အခန်း**: [GitLab API →](./03-api.md)
