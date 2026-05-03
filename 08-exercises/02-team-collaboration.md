# လေ့ကျင့်ခန်း ၂ — Team Collaboration

## 📌 ရည်ရွယ်ချက်

အဖွဲ့လိုက် ကုဒ်ရေးခြင်း workflow — branch, merge request, code review ကို လေ့ကျင့်ပါမယ်။

---

## 🎯 လေ့ကျင့်ခန်း အနှစ်ချုပ်

| အချက်အလက် | ဖော်ပြချက် |
|-----------|-----------|
| **အချိန်** | ၂၅ မိနစ် |
| **အဆင့်** | အလယ်အလတ် |
| **လိုအပ်ချက်** | လေ့ကျင့်ခန်း ၁ ပြီးမြောက်ရန် |

---

## 📝 အဆင့်ဆင့် လေ့ကျင့်ခြင်း

### အဆင့် ၁ — Feature Branch ဖန်တီးပါ

```bash
# main branch ပေါ် ပြန်သွားပါ
git checkout main
git pull

# feature branch အသစ်
git checkout -b feature/add-calculator
```

### အဆင့် ၂ — ကုဒ်ရေးပါ

```bash
# calculator.js ဖိုင် ဖန်တီး
cat > calculator.js << 'EOF'
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

function multiply(a, b) {
    return a * b;
}

function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }
    return a / b;
}

module.exports = { add, subtract, multiply, divide };
EOF
```

### အဆင့် ၃ — Test ရေးပါ

```bash
# calculator.test.js ဖိုင် ဖန်တီး
cat > calculator.test.js << 'EOF'
const { add, subtract, multiply, divide } = require('./calculator');

console.log("Testing add:", add(2, 3) === 5 ? "✅" : "❌");
console.log("Testing subtract:", subtract(5, 3) === 2 ? "✅" : "❌");
console.log("Testing multiply:", multiply(2, 3) === 6 ? "✅" : "❌");
console.log("Testing divide:", divide(6, 2) === 3 ? "✅" : "❌");

try {
    divide(1, 0);
    console.log("❌ Should have thrown error");
} catch (e) {
    console.log("✅ Division by zero caught");
}
EOF
```

### အဆင့် ၄ — Test Run ပါ

```bash
node calculator.test.js
```

ထွက်လာသင့်တဲ့ ရလဒ်:
```
Testing add: ✅
Testing subtract: ✅
Testing multiply: ✅
Testing divide: ✅
✅ Division by zero caught
```

### အဆင့် ၅ — Commit + Push

```bash
git add calculator.js calculator.test.js
git commit -m "Add: calculator with basic operations and tests"
git push -u origin feature/add-calculator
```

### အဆင့် ၆ — Merge Request ဖန်တီးပါ

1. GitLab မှာ push link ကို click လုပ်ပါ
2. MR form ဖြည့်ပါ:
   - **Title**: `Add calculator module with basic operations`
   - **Description**:

```markdown
## ဘာတွေ ပြောင်းလဲထားလဲ?
- calculator.js — add, subtract, multiply, divide functions
- calculator.test.js — unit tests

## ဘယ်လို စစ်ဆေးမလဲ?
1. `node calculator.test.js` run ပါ
2. Code review ပေးပါ

## Checklist
- [x] Code ရေးပြီး
- [x] Test ရေးပြီး
- [ ] Code review ပြီး
```

3. **Create merge request** နှိပ်ပါ

### အဆင့် ၇ — Code Review (simulate)

MR page ထဲမှာ:
1. **Changes** tab ကြည့်ပါ
2. ကုဒ်ထဲ comment ရေးပါ
3. **Approve** နှိပ်ပါ

### အဆင့် ၈ — Merge

1. **Merge** ခလုတ် နှိပ်ပါ
2. ✅ Delete source branch စစ်ဆေးပါ
3. ပြီးပါပြီ!

---

## 🔄 နောက်ထပ် လေ့ကျင့်ခန်း — Bug Fix Workflow

```bash
# 1. Bugfix branch ဖန်တီး
git checkout main
git pull
git checkout -b bugfix/divide-by-zero

# 2. calculator.js ပြင်ဆင်
# divide function ထဲ error message ပိုကောင်းအောင် ပြင်ပါ

# 3. Test ထပ်စစ်ပါ
node calculator.test.js

# 4. Commit + Push
git add calculator.js
git commit -m "Fix: improve divide by zero error message"
git push -u origin bugfix/divide-by-zero

# 5. MR ဖန်တီးပြီး merge
```

---

## ✅ ပြီးမြောက်မှု စစ်ဆေးရန်

- [ ] Feature branch ဖန်တီးပြီးပြီ
- [ ] Code + test ရေးပြီးပြီ
- [ ] MR ဖန်တီးပြီးပြီ
- [ ] Code review လုပ်ပြီးပြီ
- [ ] Merge ပြီးပြီ

---

**နောက် လေ့ကျင့်ခန်း**: [လေ့ကျင့်ခန်း ၃ — CI/CD Pipeline →](./03-cicd-pipeline.md)
