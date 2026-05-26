# LANGUAGE RULES

> Locks the project to a consistent language posture. Read before writing any identifier or doc line.

---

## 1. OFFICIAL LANGUAGES

- **Documentation language:** _(see `PROJECT_CONFIG.md` → `documentation_language`)_
- **Code language:** _(see `PROJECT_CONFIG.md` → `code_language`)_

---

## 2. CONSISTENCY RULES

- ALL docs in `ai-memory/` use the documentation language.
- ALL identifiers (vars, fns, classes, files) use the code language.
- NEVER mix languages inside a single identifier (`getUsuario` is forbidden).
- NEVER mix languages inside a single document.

---

## 3. NAMING STANDARDS

| Kind | Convention | Example |
|------|------------|---------|
| Variables | camelCase / snake_case (per stack) | `userId` / `user_id` |
| Functions | verbNoun | `fetchUser`, `validateEmail` |
| Classes / Types | PascalCase | `UserRepository` |
| Files | per stack convention | `user-repository.ts` |
| Constants | UPPER_SNAKE | `MAX_RETRIES` |
| DB tables | snake_case plural | `users`, `order_items` |
| DB columns | snake_case | `created_at` |
| API routes | kebab-case | `/api/user-sessions` |

---

## 4. HYBRID MODE (if selected)

When `documentation_language = HYBRID`:
- Headings + concept names: English.
- Long explanations: target audience language.
- Tag bilingual sections with `[EN]` / `[PT]`.

---

## 5. FORBIDDEN

- `getUsuario`, `salvarOrder`, mixed-tongue identifiers.
- Translated framework concepts (`Controlador` for `Controller`).
- Renaming standard library APIs.

---

> Violations caught by `/audit architecture`.
