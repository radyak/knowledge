## Convention over Configuration

---

### 🤔 What Is It?

> *"A developer only needs to specify unconventional aspects of the application."*
>
> — **David Heinemeier Hansson**, creator of Ruby on Rails (2003)

- Also known as: **Coding by Convention**
- Core idea: **Reasonable defaults replace boilerplate decisions**

--

## From the field

> *"The Best Code is No Code at All."*
>
> — **Jeff Atwood**, co-founder of Stack Overflow

Every decision not made = time spent building instead of configuring ⏱️

---

## 🔧 The Plumber Analogy

A plumber won't need a 50-page manual to a plumber to install a sink. Instead, he'll rely on **industry conventions**:

- 🔴 Hot pipe = left
- 🔵 Cold pipe = right
- Pipe sizes follow standards

**Nobody "configures" these every time — shared conventions guide the work.**

---

### ✅ Why It Matters (I)

| Benefit | Impact |
|---|---|
| ⚡ Faster onboarding | New devs follow patterns, not docs |
| 🧠 Less decision fatigue | Conventions answer certain questions before they're asked |

--

### ✅ Why It Matters (II)

| Benefit | Impact |
|---|---|
| 📦 Less boilerplate | Write intent, not plumbing |
| 🤝 Team consistency | Everyone navigates the same codebase |
| 🔄 Easier maintenance | Predictable = maintainable |

---

## 😰 Why Teams Are Hesitant (I)

| Concern | Reality |
|---|---|
| 🔮 **"It's magic"** — I don't know why it works | Conventions are well-documented; understanding builds confidence |
| 📚 **Learning curve** | Feels arbitrary at first — but pays off once internalized |

--

## 😰 Why Teams Are Hesitant (II)

| Concern | Reality |
|---|---|
| 🔒 **Fear of lock-in** | Framework's *APIs* lock you in, not its conventions |
| 🏚️ **Legacy codebases** — Two styles in one repo is worse than either alone | Migrate incrementally; enforce conventions on new code only |

---

## 🅰️ Some Angular examples

Project Structure Conventions

--

### 🅰️ Component Structure

```bash
ng generate component dashboard/user-card
```

automatically creates:

```
dashboard/
  user-card/
    user-card.component.ts      ← class: UserCardComponent
    user-card.component.html    ← templateUrl
    user-card.component.css     ← styleUrl
    user-card.component.spec.ts ← test file
```

**Zero config. Fully predictable. Team-wide consistency.**

--

### 🅰️ File Naming

| File suffix | Purpose |
|---|---|
| `*.component.ts` | UI component |
| `*.service.ts` | Business logic / data access |
| `*.pipe.ts` | Template transformation |
| `*.guard.ts` | Route protection |
| `*.directive.ts` | DOM behavior |
| `*.resolver.ts` | Pre-fetch route data |

Any Angular dev instantly knows *what* a file does from its name alone.

--

### 🅰️ Folder Structure

```
src/app/
  core/           ← singleton services, interceptors
  shared/         ← reusable components, pipes, directives
  features/
    dashboard/    ← feature module (self-contained)
    auth/
  app.routes.ts
  app.component.ts
```

Every Angular dev knows where to look — **no README required**.

---

## ⚠️ Where It Doesn't Fit (I)

| Situation | Why conventions fall short |
|---|---|
| 🧩 **Custom domain logic** | No existing convention maps cleanly to genuinely novel problems |
| 🏦 **Strict compliance** | Auditors require explicit, documented decisions — not implicit defaults |

--

## ⚠️ Where It Doesn't Fit (II)

| Situation | Why conventions fall short |
|---|---|
| 🔀 **Polyglot teams** | Each framework's conventions conflict, creating confusion across codebases |
| 🎯 **Wrong fit** | Conventions are opinions — diverge deliberately and document why |

---

## 📋 How to Apply It

📂 **Stick to established structure** — resist inventing new patterns without cause

📚 **Document conventions** — capture team-specific decisions in one place

🤖 **Enforce via tooling** — ESLint rules, Prettier, `ng lint`, pre-commit hooks

💬 **Make exceptions explicit** — a divergence needs a comment and a reason

---

## Summary

<div style="font-size: 0.65em">

| | Convention | Configuration |
|---|---|---|
| **Use when** | Standard patterns apply | Unique requirements |
| **Cost** | Learning curve up front | Boilerplate always |
| **Scales** | ✅ With team size | ⚠️ Gets unwieldy |
| **Discoverability** | ✅ Predictable | ⚠️ Requires docs |
| **Flexibility** | ⚠️ Bounded | ✅ Unlimited |

</div>

🏗️ **Configure only when you must. Convention is the default.**

--

## 💡 Key Takeaway

> *"Every custom line of custom code is a line that requires time, mental load, maintenance."*

**Convention eliminates the configuration that doesn't need to exist.**

---

## Links

* https://www.fullstackruby.dev/the-art-of-code/2015/01/30/the-best-code-is-the-code-nobody-writes/
* https://blog.timo-reymann.de/convention-over-configuration-the-secret-to-saner-faster-development/