# Package Registry

## 📌 အကျဉ်းချုပ်

**GitLab Package Registry** ဆိုတာ package manager အမျိုးမျိုးအတွက် built-in registry ဖြစ်ပါတယ်။

---

## 📦 Supported Package Managers

| Package Manager | Registry Type |
|----------------|-------------|
| npm | JavaScript |
| Maven | Java |
| PyPI | Python |
| NuGet | .NET |
| Conan | C/C++ |
| Helm | Kubernetes |
| Generic | အမျိုးမျိုး |

---

## 📦 npm Package

### .npmrc ဖိုင်

```ini
//gitlab.com/api/v4/projects/PROJECT_ID/packages/npm/:_authToken=YOUR_TOKEN
```

### Publish

```bash
npm publish
```

### Install

```bash
npm install @scope/package-name
```

---

## 🐍 PyPI Package

### ~/.pypirc

```ini
[distutils]
index-servers =
    gitlab

[gitlab]
repository = https://gitlab.com/api/v4/projects/PROJECT_ID/packages/pypi
username = __token__
password = YOUR_TOKEN
```

### Publish

```bash
python setup.py sdist bdist_wheel
twine upload --repository gitlab dist/*
```

---

## ☕ Maven Package

### pom.xml

```xml
<distributionManagement>
  <repository>
    <id>gitlab-maven</id>
    <url>https://gitlab.com/api/v4/projects/PROJECT_ID/packages/maven</url>
  </repository>
</distributionManagement>
```

### Publish

```bash
mvn deploy
```

---

## 📋 Package Browser

Project > **Packages & registries** > **Package registry** မှာ:
- Package list
- Version history
- Download count
- Package size

---

## 📝 အနှစ်ချုပ်

- npm, Maven, PyPI, NuGet, Helm အစရှိသည်တို့ support
- CI/CD ဖြင့် auto publish လုပ်နိုင်တယ်
- Project-level မှာ packages သိမ်းနိုင်တယ်
- Private packages အတွက် token authentication သုံးတယ်

---

**နောက်အခန်း**: [Self-hosted GitLab →](./06-self-hosted.md)
