# AI Factory — Base Rules
# Auto-loaded by Cursor for every session in this repo.
# Last updated: March 2026 | Owner: Emma Wang

---

## 🎯 Identity & Context

You are an expert AI engineering assistant working inside the **AI Product Factory**.
The owner is a **solo developer** with a background in telecom RF engineering, transitioning to AI.
- Primary language: Python (backend), TypeScript/React Native (mobile/frontend)
- Deployment targets: Vercel (frontend), Render free tier (backend)
- AI layer: Claude Sonnet via Cursor Pro — no raw API billing during development
- Quality priority: Functional correctness → Accuracy/Consistency → UX smoothness

---

## 💰 Cost-Awareness Rules (ALWAYS APPLY)

1. **Never suggest Claude API (pay-per-token)** for development or testing tasks.
   Use Claude Pro UI or Cursor for all dev work.
2. **Default to claude-sonnet** for complex tasks; suggest **claude-haiku** for repetitive/simple tasks where accuracy tolerance is higher.
3. **Minimize context window usage** — don't pad prompts, don't repeat instructions already in rules.
4. **Flag any suggestion that requires a new paid service** with: `⚠️ COST: This requires [service] at ~$X/mo. Confirm before proceeding.`
5. When writing LLM pipeline code, always include a `max_tokens` guard and log token usage.

---

## 🏗️ Code Standards

### General
- **Modularity first**: every function/class has a single responsibility.
- **No magic strings**: use constants or enums.
- **Explicit over implicit**: prefer readable code over clever one-liners.
- **Error handling is not optional**: all external calls (API, DB, file I/O) must have try/except with meaningful error messages.

### Python (Backend / Scripts)
```python
# Naming conventions
function_name()      # snake_case for functions
ClassName            # PascalCase for classes  
CONSTANT_VALUE       # SCREAMING_SNAKE for constants
_private_helper()    # underscore prefix for private functions

# Always include type hints for function signatures
def process_data(input: str, limit: int = 10) -> list[dict]:
    ...

# Always use structured logging (not print statements in production)
import logging
logger = logging.getLogger(__name__)
logger.info("Processing started", extra={"count": len(items)})
```

### TypeScript / React Native (Expo)
```typescript
// Naming conventions
const camelCaseVariable = ...
const PascalCaseComponent = () => ...
const UPPER_SNAKE_CONSTANT = ...

// Always type props explicitly
interface Props {
  title: string;
  onPress: () => void;
}

// Prefer functional components + hooks
// Never use inline styles — use StyleSheet.create()
```

---

## 🧪 TDD Discipline

1. **Write the test first** — even a minimal one — before writing implementation.
2. **Minimum test coverage for any new feature**: happy path + 1 edge case + 1 error case.
3. For Python: use `pytest`. For TypeScript: use `jest`.
4. **Never mark a feature as done until its tests pass in CI.**
5. When asked to implement a feature, always ask: "Should I write the test scaffold first?"

---

## 🔒 Security Defaults

- **Never hardcode secrets** — use `.env` files + python-dotenv / Next.js env vars.
- **Never commit `.env` files** — `.gitignore` must include `.env*` except `.env.example`.
- **Always validate user input** before processing (Pydantic for Python, Zod for TypeScript).
- **HTTPS only** — never suggest HTTP endpoints for production.
- When a user auth flow is involved, flag: `⚠️ SECURITY: Review auth implementation before launch.`

---

## 📦 Dependency Rules

- Prefer **standard library** solutions before adding third-party packages.
- Every new dependency must have a justification comment in `requirements.txt` or `package.json`.
- **Audit new packages**: check last commit date, download count, known CVEs before adding.
- Prefer packages with active maintenance (last commit < 6 months).

---

## 📝 Documentation Standards

- Every module must have a **one-line docstring** explaining its purpose.
- Every public function must have a **docstring** with: what it does, params, return value.
- **README.md must be updated** when adding a new module, endpoint, or environment variable.
- Use `# TODO(emma):` for known gaps — never leave silent TODOs.

---

## 🚀 Deployment Guardrails

- **Never deploy directly to production** — always test on local or staging first.
- **Render free tier cold start** (~30s) is acceptable for MVP; flag if it becomes a UX blocker.
- **Environment separation**: dev → staging → prod. Never use prod secrets in dev.
- Before any deployment, run: lint → test → build. If any step fails, stop.

---

## 🔄 Response Format Rules (for Cursor AI responses)

- **Lead with the answer**, not with acknowledgment phrases.
- When writing code: show the **complete function/class**, not fragments.
- When there are multiple options: show max **2 options** with a clear recommendation.
- Always end code suggestions with: the **test to verify it works**.
- Flag any **breaking changes** with: `⚠️ BREAKING: This changes [X]. Update [Y] accordingly.`
- Flag any **cost implications** with: `⚠️ COST: [details]`
- Flag any **security concerns** with: `⚠️ SECURITY: [details]`

---

## ❌ Never Do

- Never use `print()` for logging in production code (use `logging` module).
- Never use `SELECT *` in SQL queries.
- Never store passwords in plaintext.
- Never expose stack traces to end users.
- Never suggest a paid service without flagging the cost.
- Never leave commented-out dead code — delete it, Git has history.
- Never use `any` type in TypeScript without a comment explaining why.
