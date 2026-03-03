# Skill: security-review
# Purpose: Security checklist and patterns for AI Factory products before any deployment.
# Apply when: Code review, pre-deployment check, adding auth/payment/data features.
# Last updated: March 2026

---

## Pre-Deployment Security Checklist

Run through ALL items before promoting any code to production.

### 🔑 Secrets & Credentials
- [ ] No API keys, passwords, or tokens hardcoded in source code
- [ ] No secrets committed to Git (check with: `git log -p | grep -i "api_key\|password\|secret"`)
- [ ] `.env` is in `.gitignore` — only `.env.example` is committed
- [ ] All secrets are loaded via environment variables
- [ ] Render/Vercel environment variables set in dashboard (not in code)

### 🛡️ Input Validation
- [ ] All user inputs validated with Pydantic (Python) or Zod (TypeScript)
- [ ] String lengths have max limits
- [ ] Numeric inputs have min/max bounds
- [ ] File uploads (if any) have type and size limits
- [ ] Query parameters are validated before use

### 🔒 Authentication & Authorization
- [ ] Protected routes require valid auth token
- [ ] Tokens have expiry (never infinite)
- [ ] Password hashing uses bcrypt or argon2 (never MD5/SHA1)
- [ ] Rate limiting applied to auth endpoints (prevent brute force)

### 🌐 API Security
- [ ] CORS allows only known origins (not `*` in production)
- [ ] HTTPS enforced (Vercel/Render handle this automatically)
- [ ] API docs (`/docs`) disabled in production
- [ ] Error messages don't expose stack traces or internal details
- [ ] HTTP methods restricted per endpoint (GET-only routes can't POST)

### 💾 Data Security
- [ ] No PII logged (emails, names, location data)
- [ ] Database queries use parameterized statements (never string formatting)
- [ ] Sensitive data encrypted at rest if stored
- [ ] Data retention policy defined

### 💳 Payment & Financial (when applicable)
⚠️ **Flag these for Emma review before implementing:**
- [ ] Using Stripe.js (client-side) — card data never touches your server
- [ ] Webhook signatures verified (not just trusting the payload)
- [ ] Test mode confirmed before switching to live keys
- [ ] PCI compliance scope assessed

---

## Common Vulnerability Patterns to Avoid

### SQL Injection
```python
# ❌ NEVER — string formatting with user input
query = f"SELECT * FROM users WHERE city = '{city}'"

# ✅ ALWAYS — parameterized queries
query = "SELECT * FROM users WHERE city = ?"
cursor.execute(query, (city,))
```

### Sensitive Data in Logs
```python
# ❌ Never log user data
logger.info(f"User logged in: {user.email}, password: {user.password}")

# ✅ Log IDs only, never PII
logger.info(f"User logged in: user_id={user.id}")
```

### Exposed Internal Errors
```python
# ❌ Never expose internal errors to clients
@router.get("/data")
async def get_data():
    try:
        return await fetch_data()
    except Exception as e:
        raise HTTPException(500, detail=str(e))  # Exposes stack trace!

# ✅ Log internally, return generic message externally
@router.get("/data")
async def get_data():
    try:
        return await fetch_data()
    except Exception as e:
        logger.error(f"fetch_data failed: {e}", exc_info=True)
        raise HTTPException(500, detail="Service temporarily unavailable")
```

### Hardcoded Secrets
```python
# ❌ Never
ANTHROPIC_API_KEY = "sk-ant-api03-..."

# ✅ Always
import os
ANTHROPIC_API_KEY = os.environ["ANTHROPIC_API_KEY"]  # Fails fast if missing
```

---

## ⚠️ Legal & Compliance Pre-Alerts

These must be resolved BEFORE the relevant feature goes live:

| Feature | Risk | Required Action |
|---------|------|-----------------|
| User accounts / email storage | PIPEDA (Canada privacy law) | Add Privacy Policy page + data retention policy |
| Premium subscriptions (OBM RecFind) | Payment processing compliance | Review Stripe ToS; provincial tax obligations |
| Web scraping city recreation data | Terms of service violation risk | Verify each city's data usage terms; add cache layer to minimize requests |
| AI-generated analysis reports (P2) | Financial advice liability | Add "Not financial advice" disclaimer on all outputs |
| DTC tea sales | Consumer protection law | Return policy, shipping terms, product liability |

---

## Render + Vercel Security Defaults

```bash
# Render — set these environment variables in dashboard
ENVIRONMENT=production
ALLOWED_ORIGINS=["https://yourdomain.vercel.app"]

# Vercel — set in project settings
NEXT_PUBLIC_API_URL=https://your-api.onrender.com
# Never prefix secret vars with NEXT_PUBLIC_ — they become client-side!
```

---

## Security Review Sign-off Template

Copy this into your PR description or commit message before deploying:

```
## Security Review ✅

- [ ] No secrets in code or git history
- [ ] All inputs validated
- [ ] CORS restricted to known origins  
- [ ] Error messages sanitized
- [ ] Auth implemented correctly (if applicable)
- [ ] No PII in logs
- [ ] Legal/compliance flags reviewed with Emma

Reviewed by: Emma Wang | Date: ___________
```
