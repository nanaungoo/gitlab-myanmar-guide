# Wiki နှင့် Documentation

## 📌 အကျဉ်းချုပ်

GitLab မှာ ပရောဂျက် documentation ရေးရန် နည်းလမ်း အမျိုးမျိုး ရှိပါတယ်။

---

## 📖 Wiki

GitLab Wiki က ပရောဂျက် documentation ရေးရန် built-in wiki system ဖြစ်ပါတယ်။

### Wiki ဖွင့်ခြင်း

Project > Wiki နှိပ်ပါ

### Wiki page ဖန်တီးခြင်း

1. **New page** နှိပ်ပါ
2. စာမျက်နှာ အမည် ထည့်ပါ
3. Markdown ဖြင့် ရေးပါ
4. **Create page** နှိမ့်ပါ

### Wiki Features

- Markdown support
- Sidebar navigation
- Git clone/push (wiki repo)
- History tracking

---

## 📄 README.md

Project root ထဲမှာ `README.md` ဖိုင် ထည့်ပါ။ GitLab က project page မှာ အလိုအလျောက် ပြပေးပါတယ်။

### README.md Template

```markdown
# Project Name

## အကျဉ်းချုပ်
ဒီ project ရဲ့ ရည်ရွယ်ချက်

## ထည့်သွင်းပုံ
Installation steps

## အသုံးပြုပုံ
Usage examples

## Contributing
ပါဝင်ကူညီပုံ

## License
MIT
```

---

## 📚 GitLab Pages

Static website hosting service ဖြစ်ပါတယ်။ Documentation site, blog, portfolio အတွက် သုံးနိုင်ပါတယ်။

### Pages ဖန်တီးခြင်း

1. `.gitlab-ci.yml` ထဲမှာ pages job ထည့်ပါ
2. `public/` ဖိုလ်ဒါထဲမှာ static files ထားပါ
3. Push လုပ်ပါ

```yaml
pages:
  stage: deploy
  script:
    - mkdir public
    - cp index.html public/
  artifacts:
    paths:
      - public
  only:
    - main
```

---

## 📝 Docs as Code

Documentation ကို code နဲ့ အတူတူ version control လုပ်နိုင်ပါတယ်:

```
docs/
├── getting-started.md
├── api-reference.md
├── configuration.md
└── troubleshooting.md
```

---

## 📝 အနှစ်ချုပ်

- Wiki က built-in documentation system
- README.md က project page မှာ အလိုအလျောက် ပြတယ်
- GitLab Pages ဖြင့် static site host နိုင်တယ်
- Docs as code approach ဖြင့် documentation version control လုပ်နိုင်တယ်

---

**နောက်အခန်း**: [Merge Request ဖန်တီးခြင်း →](../05-merge-requests/01-creating-mr.md)
