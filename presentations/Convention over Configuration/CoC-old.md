<!-- Convention over Configuration Presentation -->

## Convention over Configuration

---

### What is it?

> **“Convention over configuration means a developer only needs to specify unconventional aspects of the application.”**  
> — Martin Fowler, [*Convention over Configuration*](https://martinfowler.com/bliki/ConventionOverConfiguration.html)

- Also known as: **Coding by Convention**
- Philosophy: **Defaults > Boilerplate**

---

## Why it matters

✅ **Reduces decision fatigue**  
✅ **Fewer config files, less boilerplate**  
✅ **Faster onboarding for new devs**

---

## Real-world example

**Hiring a Plumber**

When you hire a plumber to install a sink, you don’t hand them a 50-page manual on how pipes should connect.

Instead, you rely on **industry conventions**:
- Pipes connect hot to hot, cold to cold.
- Drainage angles follow code.
- Materials and sizes follow standards.

**No need to “configure” every detail — conventions guide the work!**

Alternative phrasing:

> Electricians follow wiring codes: black is hot, white is neutral, green is ground — nobody “configures” these each time.

This keeps the concept tangible: industry standards = coding conventions, custom blueprints = manual configuration.
---

## Code example pt. 1

**Angular Framework**

- **CLI generates structure with conventions**:
  - `ng generate component my-button` → creates `my-button` folder with TS, HTML, CSS, and spec files.
- Follows naming and folder conventions:
  - Components in `app/`
  - Modules end with `.module.ts`
  - Services end with `.service.ts`

---

## Code example pt. 2

**Without Convention**

```typescript
// custom-named component
@Component({
  selector: 'foo-bar',
  templateUrl: './weird-name.html',
  styleUrls: ['./strange-style.css']
})
export class Xyz {}
```

**With Convention**

```ruby
ng generate component my-button
// my-button.component.ts
@Component({
  selector: 'app-my-button',
  templateUrl: './my-button.component.html',
  styleUrls: ['./my-button.component.css']
})
export class MyButtonComponent {}
```

---

## Tips to Apply It

    📂 Stick to project conventions — naming, structure, patterns.

    📚 Document your team’s conventions.

    ✅ Prefer sensible defaults when designing frameworks/tools.

    🔍 Automate linting/checks for convention violations.

---

## Key Takeaway

“When in doubt, follow the convention. Configure only when you must.”