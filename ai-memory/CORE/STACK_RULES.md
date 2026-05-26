# STACK RULES

> Concrete tech choices and the rules around them. Binding.

---

## 1. LANGUAGES & RUNTIMES

| Layer | Language | Version | Why |
|-------|----------|---------|-----|
| | | | |

---

## 2. FRAMEWORKS

| Purpose | Framework | Version | Notes |
|---------|-----------|---------|-------|
| | | | |

---

## 3. DATABASES

| Use | Engine | Version | Schema location |
|-----|--------|---------|-----------------|
| | | | |

---

## 4. INFRASTRUCTURE

- **Hosting:** _(cloud, on-prem, hybrid)_
- **CI/CD:** _(provider, pipeline file)_
- **Observability:** _(metrics, traces, logs stack)_

---

## 5. DEPENDENCY POLICY

- **Allowed:** _(curated list or "any vetted via PR")_
- **Forbidden:** _(libraries banned and why)_
- **Upgrade cadence:** _(security patches, majors, lockfile)_

---

## 6. BUILD & PACKAGE

- **Package manager:** _(npm, pnpm, pip, cargo, ...)_
- **Build tool:** _(vite, webpack, gradle, ...)_
- **Lockfile committed:** _(yes/no)_

---

## 7. TESTING STACK

| Type | Tool | Where |
|------|------|-------|
| Unit | | |
| Integration | | |
| E2E | | |

---

> Anti-hallucination: never invent a version, dependency, or framework. Confirm by reading `package.json` / `pyproject.toml` / equivalent.
