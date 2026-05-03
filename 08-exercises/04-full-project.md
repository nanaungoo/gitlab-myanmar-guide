# လေ့ကျင့်ခန်း ၄ — Full Project

## 📌 ရည်ရွယ်ချက်

ယခင် လေ့ကျင့်ခန်းများ အားလုံးကို ပေါင်းစည်းပြီး ပြည့်စုံတဲ့ project တစ်ခု တည်ဆောက်ပါမယ်။

---

## 🎯 လေ့ကျင့်ခန်း အနှစ်ချုပ်

| အချက်အလက် | ဖော်ပြချက် |
|-----------|-----------|
| **အချိန်** | ၄၅ မိနစ် |
| **အဆင့်** | အဆင့်မြင့် |
| **လိုအပ်ချက်** | လေ့ကျင့်ခန်း ၁-၃ ပြီးမြောက်ရန် |

---

## 📋 Project: Todo List API

Node.js ဖြင့် simple REST API တစ်ခု တည်ဆောက်ပြီး GitLab features အားလုံး လေ့ကျင့်ပါမယ်။

---

## 📝 အဆင့်ဆင့် တည်ဆောက်ခြင်း

### အဆင့် ၁ — Project Setup

```bash
# Project အသစ် ဖန်တီးပါ (GitLab မှာ)
# အမည်: todo-list-api

# Clone
git clone https://gitlab.com/YOUR_USERNAME/todo-list-api.git
cd todo-list-api
```

### အဆင့် ၂ — Project Structure

```bash
# ဖိုလ်ဒါ structure ဖန်တီးပါ
mkdir -p src test docs

# ဖိုင်များ ဖန်တီးပါ
touch src/index.js src/routes.js src/models/todo.js
touch test/todo.test.js
touch .gitlab-ci.yml .gitignore README.md
touch package.json
```

### အဆင့် ၃ — Code ရေးပါ

**package.json:**

```json
{
  "name": "todo-list-api",
  "version": "1.0.0",
  "description": "Simple Todo List REST API",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "test": "node test/todo.test.js",
    "lint": "echo 'Running linter...'"
  },
  "keywords": ["api", "todo", "nodejs"],
  "license": "MIT"
}
```

**src/models/todo.js:**

```javascript
// In-memory todo storage
let todos = [];
let nextId = 1;

function getAll() {
    return todos;
}

function getById(id) {
    return todos.find(t => t.id === id);
}

function create(title) {
    const todo = {
        id: nextId++,
        title,
        completed: false,
        createdAt: new Date().toISOString()
    };
    todos.push(todo);
    return todo;
}

function update(id, updates) {
    const todo = getById(id);
    if (!todo) return null;
    if (updates.title !== undefined) todo.title = updates.title;
    if (updates.completed !== undefined) todo.completed = updates.completed;
    return todo;
}

function remove(id) {
    const index = todos.findIndex(t => t.id === id);
    if (index === -1) return false;
    todos.splice(index, 1);
    return true;
}

function clearAll() {
    todos = [];
    nextId = 1;
}

module.exports = { getAll, getById, create, update, remove, clearAll };
```

**test/todo.test.js:**

```javascript
const Todo = require('../src/models/todo');

let passed = 0;
let failed = 0;

function assert(condition, message) {
    if (condition) {
        console.log(`✅ ${message}`);
        passed++;
    } else {
        console.log(`❌ ${message}`);
        failed++;
    }
}

// Setup
Todo.clearAll();

// Tests
const todo1 = Todo.create("Learn GitLab");
assert(todo1.id === 1, "Create todo with id 1");
assert(todo1.title === "Learn GitLab", "Title is correct");
assert(todo1.completed === false, "Default not completed");

const todo2 = Todo.create("Learn CI/CD");
assert(Todo.getAll().length === 2, "Two todos exist");

const found = Todo.getById(1);
assert(found.title === "Learn GitLab", "Find by id works");

const updated = Todo.update(1, { completed: true });
assert(updated.completed === true, "Update todo works");

const removed = Todo.remove(2);
assert(removed === true, "Remove todo works");
assert(Todo.getAll().length === 1, "One todo remains");

// Summary
console.log(`\n📊 Results: ${passed} passed, ${failed} failed`);
if (failed > 0) process.exit(1);
```

### အဆင့် ၄ — .gitignore

```gitignore
node_modules/
.env
*.log
coverage/
dist/
.DS_Store
```

### အဆင့် ၅ — .gitlab-ci.yml

```yaml
image: node:18

stages:
  - test
  - build
  - deploy

cache:
  key:
    files:
      - package.json
  paths:
    - node_modules/

test:
  stage: test
  script:
    - npm test
  rules:
    - if: $CI_MERGE_REQUEST_IID
    - if: $CI_COMMIT_BRANCH == "main"

build:
  stage: build
  script:
    - echo "Building..."
    - echo "Build complete!"
  artifacts:
    paths:
      - build/
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

deploy-staging:
  stage: deploy
  script:
    - echo "Deploying to staging..."
  environment:
    name: staging
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
```

### အဆင့် ၆ — README.md

```markdown
# 📝 Todo List API

Simple REST API for managing todo items.

## Features
- ✅ Create, Read, Update, Delete todos
- ✅ In-memory storage
- ✅ Unit tests included
- ✅ CI/CD pipeline

## Getting Started

\`\`\`bash
npm install
npm start
\`\`\`

## Testing

\`\`\`bash
npm test
\`\`\`

## CI/CD

![Pipeline](https://gitlab.com/YOUR_USERNAME/todo-list-api/badges/main/pipeline.svg)

## License
MIT
```

### အဆင့် ၇ — Feature Branch Workflow

```bash
# main branch
git add .
git commit -m "Initial: project setup with todo model and tests"
git push -u origin main

# Feature: add validation
git checkout -b feature/add-validation
# src/models/todo.js ပြင်ဆင် — create function ထဲ validation ထည့်
git add src/models/todo.js
git commit -m "Add: validation for todo creation"
git push -u origin feature/add-validation
# MR ဖန်တီးပါ

# Feature: add search
git checkout main
git pull
git checkout -b feature/add-search
# search function ထပ်ထည့်
git add src/models/todo.js
git commit -m "Add: search functionality"
git push -u origin feature/add-search
# MR ဖန်တီးပါ
```

---

## 📊 GitLab Features Checklist

ဤ project မှာ အောက်ပါ features များ အသုံးပြုပါ:

- [ ] **Repository** — Code သိမ်းဆည်းခြင်း
- [ ] **Branches** — Feature branches ဖန်တီးခြင်း
- [ ] **Merge Requests** — Code review workflow
- [ ] **CI/CD Pipeline** — Auto test + build
- [ ] **Issues** — Bug/feature tracking
- [ ] **Labels** — Issue categorization
- [ ] **Milestone** — Sprint planning
- [ ] **README** — Documentation
- [ ] **Protected Branch** — main branch protection
- [ ] **Pipeline Badge** — Status display

---

## ✅ ပြီးမြောက်မှု စစ်ဆေးရန်

- [ ] Project structure ဖန်တီးပြီးပြီ
- [ ] Code + test ရေးပြီးပြီ
- [ ] CI/CD pipeline အောင်မြင်ပြီ
- [ ] Feature branches + MR workflow လေ့ကျင့်ပြီးပြီ
- [ ] Issues + labels အသုံးပြုပြီးပြီ
- [ ] README documentation ပြီးပြီ

---

## 🎉 ဂုဏ်ယူပါ!

ဒီအဆင့်ထိ ပြီးမြောက်ရင် GitLab ရဲ့ core features အားလုံးကို လက်တွေ့ လေ့ကျင့်ပြီးဖြစ်ပါပြီ။ ဆက်လက်ပြီး:

- **Real project** တစ်ခု စတင်ပါ
- **Open source** project တွေမှာ contribute လုပ်ပါ
- **Team** နဲ့ အတူတူ အလုပ်လုပ်ပါ
- **CI/CD** ကို real deployment အတွက် သုံးပါ

---

**ပြန်ကြည့်ရန်**: [README →](../README.md) | [Cheat Sheet →](../appendix/01-git-cheat-sheet.md)
