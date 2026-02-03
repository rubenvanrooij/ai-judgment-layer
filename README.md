# ai-judgment-layer

An AIBAC (AI-Based Access Control) implementation for Node.js.

> ⚠️ **What could possibly go wrong?**

## What is this?

You know how permissions are supposed to be deterministic, auditable, and predictable? This is the opposite of that.

AIBAC lets an AI decide who can do what. AIBAC is for people who found RBAC too boring and ABAC too comprehensible.

## Installation

```bash
npm install ai-judgment-layer
```

## Usage

```typescript
import { AIJudgmentLayer } from 'ai-judgment-layer';

const judgment = new AIJudgmentLayer({
  provider: 'anthropic',
  model: 'claude-sonnet-4-20250514',
  apiKey: process.env.ANTHROPIC_API_KEY,
  fallback: 'deny', // for when the AI is "thinking"
});

// Describe your security policy like you're explaining it to an intern
judgment.addPolicy(`
  Employees can access customer data if they have a good reason.
  "Curiosity" is not a good reason.
  Managers can do more stuff, probably.
`);

const decision = await judgment.evaluate({
  subject: { id: 'alice', role: 'engineer' },
  action: 'delete',
  resource: { type: 'production-database', id: 'main' },
  context: { reason: 'it is friday and i am mass deleting data for fun' },
});

// decision.allow = false
// decision.confidence = 0.97
// decision.reasoning = "The stated reason explicitly mentions 'for fun' which..."
```

## Choosing Your Model

This is the most important architectural decision you'll make:

| Model | Your Permissions Become |
|-------|------------------------|
| Grok | Chaotic, edgy, politically charged |
| Claude | Cautious, might over-refuse, will write you an essay about why |
| GPT-4 | Generally sensible but will confidently grant access to things it shouldn't |
| Llama (self-hosted) | Your ops team's problem at 3am |

Choose wisely. Or don't. The AI will decide anyway.

## Configuration

```typescript
const judgment = new AIJudgmentLayer({
  provider: 'anthropic',
  model: 'claude-sonnet-4-20250514',
  apiKey: process.env.ANTHROPIC_API_KEY,
  timeout: 500,
  fallback: 'deny',
  requireConfidence: 0.85, // below this, deny and blame the AI
});
```

## FAQ

**Is this production-ready?**

Define "ready."

**How do I explain to auditors that an AI made the access decision?**

Slowly, with diagrams, and possibly a lawyer present.

**What if the AI hallucinates a permission?**

That's not a bug, it's a "contextual access grant."

**Can I use this for compliance-critical systems?**

You *can* do a lot of things.

## Known Limitations

- Non-deterministic (same request, different vibes, different result)
- Adds 100-500ms latency (your SREs will love this)
- Vulnerable to prompt injection via creative resource naming
- "The AI said it was fine" is not a valid incident response

## When To Use This

✅ You've read this entire README and still think it's a good idea

✅ Your threat model includes "chaos engineering but for IAM"

✅ You want to be mass deleting data for fun

## License

MIT — because we're not liable for what the AI decides.

---

*"We trained the model on 10,000 SOC 2 reports. It now denies everything."*