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
| 🧠 Less decision fatigue | Skip bikeshedding on names and structure |
| 📦 Less boilerplate | Write intent, not plumbing |

--

### ✅ Why It Matters (II)

| Benefit | Impact |
|---|---|
| 🤝 Team consistency | Everyone navigates the same codebase |
| 🔄 Easier maintenance | Predictable = maintainable |

--

## ⚡ Onboarding Speed

A developer new to your Angular project can navigate it **without a guide** — because Angular CLI conventions are shared knowledge across the entire ecosystem.

> Where is the routing for `Dashboard`?
> → `dashboard/dashboard-routing.module.ts` — obvious by convention.

--

## 🧠 Less Decision Fatigue

Without conventions, every project starts with debates:

- Where do we put shared types?
- How do we name services?
- Should tests live next to source or in a `__tests__` folder?

Conventions **answer these questions before they're asked**.

---

## 😰 Why Teams Are Hesitant

Convention over configuration isn't universally embraced — here's why:

--

## 😰 "It feels like magic"

When Angular registers a service just because it ends with `.service.ts` and is in the right folder, some devs feel **they've lost control**.

*"I don't know why this works — so I don't trust it."*

**Reality:** the "magic" is just well-documented convention. Understanding it builds confidence.

--

## 📚 Learning Curve

Conventions **must be learned** before they feel natural.

- Angular's file naming rules
- Module vs. standalone component patterns
- Lazy-loading path conventions

Until internalized, conventions feel like **arbitrary constraints**.

--

## 🔒 Fear of Lock-in

*"If we rely on Angular CLI conventions, we're locked into Angular."*

**Reality:** conventions are mostly about **internal code organization**. Switching frameworks is rarely blocked by naming conventions — it's blocked by framework APIs.

--

## 🏚️ Legacy Codebases

Teams with existing non-conventional structures fear **partial migration**:
two styles in one repo is worse than either alone.

**Mitigation:** migrate incrementally, lint for new code only, document the transition.

---

## 🅰️ Angular: CLI Conventions in Action

```bash
ng generate component dashboard/user-card
```

Automatically creates:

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

## 🅰️ Angular: Naming Conventions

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

## 🅰️ Angular: With vs. Without Convention

**❌ Without Convention**

```typescript
@Component({
  selector: 'foo-bar',
  templateUrl: './weird-name.html',
  styleUrls: ['./strange-style.css']
})
export class Xyz {}  // What does this do?
```

**✅ With Convention**

```typescript
@Component({
  selector: 'app-user-card',
  templateUrl: './user-card.component.html',
  styleUrls: ['./user-card.component.css']
})
export class UserCardComponent {}  // Crystal clear.
```

--

## 🅰️ Angular: Lazy Loading Convention

**Without convention** — explicit, verbose:

```typescript
{
  path: 'dashboard',
  loadChildren: () =>
    import('./dashboard/dashboard.module')
      .then(m => m.DashboardModule)
}
```

**With convention** — standalone component default export:

```typescript
{
  path: 'dashboard',
  loadComponent: () => import('./dashboard/dashboard.component')
}
```

Convention: *the default export of the file **is** the component.* No `.then()` needed.

--

## 🅰️ Angular: Folder Structure Convention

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

## ⚠️ Where It Doesn't Fit

Convention over configuration has real limits.

--

## ⚠️ Highly Custom Domain Logic

If your domain is genuinely unique — e.g., a DSL for financial instruments — no existing convention maps cleanly to your concepts.

**Forcing a framework's conventions onto novel problems produces awkward code.**

Convention works best when the problem domain is well-understood.

--

## ⚠️ Strict Compliance Requirements

Regulated industries (banking, healthcare, aviation) sometimes require **explicit, auditable configuration** — implicit defaults are not acceptable when auditors need to see every decision documented.

Convention is fine for app structure; explicit config is required for security policies, data retention rules, and access controls.

--

## ⚠️ Cross-Framework / Polyglot Teams

When a team works across Angular, React, and Vue simultaneously, each framework's conventions **conflict with each other**.

Imposing one project's conventions on another creates confusion rather than clarity.

--

## ⚠️ When the Convention Is Wrong for You

Conventions are *opinions*. If Angular's module boundary conventions don't fit your micro-frontend strategy, **break the convention deliberately** — and document why.

> *"Follow the convention until you can't — then diverge explicitly."*

---

## 📋 How to Apply It

🔧 **Use the CLI** — `ng generate` enforces conventions automatically

📂 **Stick to framework structure** — resist inventing new patterns without cause

📚 **Write a `CONVENTIONS.md`** — capture team-specific decisions in one place

🤖 **Enforce via tooling** — ESLint rules, Prettier, `ng lint`, pre-commit hooks

💬 **Make exceptions explicit** — a divergence needs a comment and a reason

🧑‍🏫 **Onboard via conventions** — teach the "why" behind each pattern, not just the rule

---

## 💡 Key Takeaway

> *"Every line of configuration is a line that has to be read, understood, and maintained."*

**Convention eliminates the configuration that doesn't need to exist.**

---

## Summary

| | Convention | Configuration |
|---|---|---|
| **Use when** | Standard patterns apply | Unique requirements |
| **Cost** | Learning curve up front | Boilerplate always |
| **Scales** | ✅ With team size | ⚠️ Gets unwieldy |
| **Discoverability** | ✅ Predictable | ⚠️ Requires docs |
| **Flexibility** | ⚠️ Bounded | ✅ Unlimited |

🏗️ **Configure only when you must. Convention is the default.**


---

## Links

* https://www.fullstackruby.dev/the-art-of-code/2015/01/30/the-best-code-is-the-code-nobody-writes/
* https://blog.timo-reymann.de/convention-over-configuration-the-secret-to-saner-faster-development/