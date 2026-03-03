# Skill: cost-aware-llm-pipeline
# Purpose: Design and review LLM pipelines that maximize output quality while minimizing token cost.
# Apply when: Designing any feature that calls Claude/OpenAI API, building prompts, reviewing LLM code.
# Last updated: March 2026

---

## Core Cost Formula

```
Total Cost = (input_tokens + output_tokens) × model_price_per_token × call_frequency
```

**Model Price Reference (Claude, as of early 2026):**

| Model | Input (per 1M tokens) | Output (per 1M tokens) | Best For |
|-------|-----------------------|------------------------|----------|
| claude-haiku-3 | ~$0.25 | ~$1.25 | Classification, extraction, simple Q&A |
| claude-sonnet | ~$3.00 | ~$15.00 | Complex reasoning, code generation, analysis |
| claude-opus | ~$15.00 | ~$75.00 | Research, strategy — use sparingly |

**Rule:** Default to Haiku for structured tasks. Use Sonnet only when reasoning depth is proven necessary.

---

## Prompt Engineering for Cost Reduction

### 1. System Prompt Caching (save 90% on repeated system prompts)
```python
# ✅ Use cache_control for static system prompts
messages = [
    {
        "role": "user",
        "content": [
            {
                "type": "text",
                "text": system_prompt,
                "cache_control": {"type": "ephemeral"}  # Cache this block
            },
            {
                "type": "text", 
                "text": user_query  # This changes every call
            }
        ]
    }
]
```

### 2. Minimize System Prompt Size
```python
# ❌ BAD — verbose, redundant
system = """
You are a helpful AI assistant that is designed to help users with their questions.
You should always be polite and professional. You should provide accurate information.
When answering questions, please make sure to be thorough and complete.
"""

# ✅ GOOD — dense, no filler
system = """
You are a precise assistant. Be concise. Prioritize accuracy over completeness.
Output format: JSON only, no preamble.
"""
```

### 3. Output Length Control
```python
# Always set max_tokens — never let it run to model default
response = client.messages.create(
    model="claude-haiku-3",
    max_tokens=512,        # ← Always set this explicitly
    messages=messages
)

# For structured outputs, prompt for brevity
prompt += "\nRespond in under 200 words. No preamble."
```

### 4. Batch Similar Requests
```python
# ❌ BAD — 10 separate API calls
for item in items:
    result = call_llm(item)

# ✅ GOOD — 1 call with batched items
batch_prompt = f"Process each item below. Output a JSON array.\nItems:\n{json.dumps(items)}"
results = call_llm(batch_prompt)
```

---

## LLM Pipeline Code Template (Python / FastAPI)

```python
import anthropic
import logging
import time
from typing import Optional

logger = logging.getLogger(__name__)

# ── Cost-optimized LLM call wrapper ──────────────────────────────────────────

MODELS = {
    "fast": "claude-haiku-3-5",       # Use for simple tasks
    "smart": "claude-sonnet-4-5",     # Use for complex reasoning
}

def call_llm(
    prompt: str,
    system: str = "",
    model: str = "fast",              # Default to cheap model
    max_tokens: int = 512,            # Always cap output
    temperature: float = 0.3,         # Lower = more consistent, cheaper (fewer retries)
) -> dict:
    """
    Cost-aware LLM call with logging and error handling.
    
    Args:
        prompt: User message
        system: System prompt (keep short)
        model: "fast" (haiku) or "smart" (sonnet)
        max_tokens: Hard cap on output tokens
        temperature: 0.0-1.0, lower = more deterministic
    
    Returns:
        {"text": str, "input_tokens": int, "output_tokens": int, "cost_usd": float}
    """
    client = anthropic.Anthropic()  # Uses ANTHROPIC_API_KEY env var
    model_id = MODELS.get(model, MODELS["fast"])
    
    start = time.time()
    try:
        response = client.messages.create(
            model=model_id,
            max_tokens=max_tokens,
            temperature=temperature,
            system=system,
            messages=[{"role": "user", "content": prompt}]
        )
        
        # Log usage for cost tracking
        usage = response.usage
        cost = estimate_cost(usage.input_tokens, usage.output_tokens, model)
        latency = time.time() - start
        
        logger.info(
            "LLM call completed",
            extra={
                "model": model_id,
                "input_tokens": usage.input_tokens,
                "output_tokens": usage.output_tokens,
                "cost_usd": cost,
                "latency_s": round(latency, 2)
            }
        )
        
        return {
            "text": response.content[0].text,
            "input_tokens": usage.input_tokens,
            "output_tokens": usage.output_tokens,
            "cost_usd": cost
        }
        
    except anthropic.APIError as e:
        logger.error(f"LLM API error: {e}")
        raise


def estimate_cost(input_tokens: int, output_tokens: int, model: str) -> float:
    """Estimate USD cost of an LLM call."""
    prices = {
        "fast":  {"input": 0.25 / 1e6, "output": 1.25 / 1e6},
        "smart": {"input": 3.00 / 1e6, "output": 15.00 / 1e6},
    }
    p = prices.get(model, prices["fast"])
    return round(input_tokens * p["input"] + output_tokens * p["output"], 6)
```

---

## Cost Review Checklist

When reviewing any LLM pipeline, verify all items below:

- [ ] Model is the cheapest one that meets quality requirements
- [ ] `max_tokens` is set explicitly (never default)
- [ ] System prompt is under 500 tokens
- [ ] Similar requests are batched when possible
- [ ] Cache control is used for static system prompts
- [ ] Token usage is logged per call
- [ ] Monthly cost projection has been calculated before shipping
- [ ] Fallback to Haiku is implemented if Sonnet rate-limits

---

## Monthly Cost Projection Template

```python
# Run this before shipping any LLM feature
def project_monthly_cost(
    calls_per_day: int,
    avg_input_tokens: int,
    avg_output_tokens: int,
    model: str = "fast"
) -> dict:
    daily_cost = estimate_cost(
        calls_per_day * avg_input_tokens,
        calls_per_day * avg_output_tokens,
        model
    )
    return {
        "daily_usd": daily_cost,
        "monthly_usd": daily_cost * 30,
        "annual_usd": daily_cost * 365
    }

# Example: 100 users/day, 500 input tokens, 200 output tokens, haiku
print(project_monthly_cost(100, 500, 200, "fast"))
# → {"daily_usd": 0.037, "monthly_usd": 1.12, "annual_usd": 13.6}
```
