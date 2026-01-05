# Gemini CLI Development Guidelines

## 🚨 Critical Principles

### 1. Build the minimal working solution first

- Ship the simplest code that satisfies the requirement
- Skip advanced syntax, optimizations, or abstractions until basic behaviour is verified
- Favor classic, obvious constructs (e.g., `function` over newer syntax) for first pass

### 2. Verify everything

- Confirm APIs, data contracts, and assumptions with real references before coding
- If verification is impossible, pause and escalate instead of guessing
- Base implementations on observed structures, not speculation

### 3. Enforce loose coupling

- Keep each module independent and testable in isolation
- Communicate through clear, narrow interfaces; avoid reaching into other modules' internals
- Prevent shared mutable state and deep dependency chains

### 4. Maintain strict MVC separation

- **Model** handles data and business rules only
- **View** renders UI and styling only
- **Controller** orchestrates models and views only
- Never mix concerns—refactor immediately if layers start to blur

## 🏗️ Architecture Standards

### Module Design

```
✅ GOOD:
- One responsibility per module
- Simple inputs produce simple outputs
- Module can run and be tested alone
- Communicates via basic, well-defined interfaces

❌ BAD:
- Module depends on internal details of others
- Long dependency chains or shared state
- Overly clever patterns where straightforward code works
```

### MVC Implementation

```javascript
// ✅ GOOD - responsibilities are isolated
// Model
class UserModel {
  getUser(id) { return userData; }
}

// View
function UserView(user) {
  return `<div class="user">${user.name}</div>`;
}

// Controller
function UserController() {
  const user = model.getUser(1);
  return view(user);
}

// ❌ BAD - concerns mixed together
class User {
  getUser(id) {
    return `<div style="color:red">${userData.name}</div>`;
  }
}
```

## 📋 Implementation Workflow

### Step 1: Minimal Working Version

```
1. Identify the essential behaviour
2. Implement it with the simplest code
3. Validate it works end-to-end
4. Stop—do not add extras yet
```

### Step 2: Modularize

```
1. Split into Model, View, Controller modules
2. Keep files focused on a single purpose
3. Define lightweight interfaces between pieces
4. Test each module independently
```

### Step 3: Enhance Gradually

```
1. Add improvements one at a time
2. Preserve loose coupling and MVC boundaries
3. Refactor promptly when complexity grows
```

## 🛠️ Practical Patterns

### Feature kickoff

```javascript
// Minimal version
function getUsers() {
  return [{ id: 1, name: "John" }];
}

// Structured version
// models/user.js
function getUsers() {
  return [{ id: 1, name: "John" }];
}

// views/userList.js
function renderUsers(users) {
  return users.map(u => `<li>${u.name}</li>`).join('');
}

// controllers/userController.js
function showUsers() {
  const users = getUsers();
  return renderUsers(users);
}
```

### Module communication

```javascript
// ✅ GOOD - simple contract
export function processData(input) {
  return { result: input * 2 };
}

// ❌ BAD - unnecessary complexity
export class ComplexProcessor {
  constructor(dependency1, dependency2, config) {}
}
```

## ⚠️ Delivery Priorities

1. Functionality: Does the minimal version work?
2. Separation: Are MVC boundaries untouched?
3. Simplicity: Are modules lightweight and independent?
4. Clarity: Can another developer grasp it instantly?

## 🚫 Avoid

- Using bleeding-edge features when basic syntax will do
- Complex dependency-injection or service locators
- Embedding view logic in models
- Sharing mutable state across modules
- Over-engineering straightforward problems
- Layering features before the core path is verified

## 💡 Quick Checklist

- [ ] What is the simplest way to deliver this?
- [ ] Are Model, View, Controller cleanly separated?
- [ ] Is every module independent and easy to test?
- [ ] Am I relying on proven patterns?

## 🔧 Debug Playbook

1. Remove recent additions until the bug disappears
2. Narrow the issue to a single module
3. Fix with the smallest possible change
4. Re-test each module in isolation

## 🔗 Gemini CLI MCP Usage

| Task | Server | Purpose |
|------|--------|---------|
| Verify APIs & data | `context7`, `tavily-remote-mcp` | Inspect real payloads before coding |
| Edit & refactor | `serena` | Apply structured code changes |
| Track project knowledge | `memory` | Persist and retrieve long-term context |
| Deep reasoning | `sequential-thinking` | Plan multi-step problem solving |
| Browser debugging | `chrome-devtools` | Inspect and debug web apps |
| UI automation & tests | `playwright` | Validate behaviour end-to-end |

---

**Stay vigilant:** start simple, keep it simple, only add complexity when facts demand it.

## 📂 Project Documentation Source of Truth

Gemini CLIエージェントとサブエージェントは、プロジェクト直下の以下Markdownを常に参照し、変更時は更新する：

- `docs/requirements.md` – 仕様書
- `docs/design.md` – 設計書
- `docs/database_design.md` – データベース設計書
- `docs/ui_design.md` – UIデザイン設計書
- `docs/api_design.md` – API設計書
- `docs/tasks.md` – TODOリスト

### ドキュメント運用ルール

- 作業開始前に関連ドキュメントを確認する
- 実装変更があれば該当ドキュメントを更新する
- 新機能は仕様書とTODOリストへ反映する
- データ構造変更時はDB設計書とAPI設計書を同期する

---

- 開発環境でNext.jsサーバーを起動する際はポート3000を使用し、占有されている場合はプロセスを解放してから起動すること。
