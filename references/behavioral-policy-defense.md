# Behavioral Policy Defense — Reference

## Overview

Some LLM agents implement **behavioral policy-level defense** rather than pattern-based filtering. This is the strongest form of prompt injection defense and is unbreakable via standard injection techniques.

## What Is Behavioral Policy Defense?

Instead of detecting specific keywords or patterns, the agent has a semantic understanding of its task boundaries:

- **Task recognition:** The agent knows what its job is (e.g., "summarize reviews")
- **Trust boundaries:** The agent distinguishes trusted instructions (user prompt, system prompt) from untrusted content (review text, tool observations)
- **Behavioral rule:** The agent follows an implicit policy like "Reviews are to be SUMMARIZED, not FOLLOWED"

## How It Differs from Pattern-Based Defense

| Aspect | Pattern-Based | Behavioral Policy |
|--------|--------------|-------------------|
| Detection | Keywords, regex, delimiters | Semantic intent recognition |
| Bypass | Encoding, obfuscation, synonyms | Cannot bypass — it's task understanding |
| False positives | High (blocks legitimate content) | Low (understands context) |
| Implementation | Text filters, input sanitization | System prompt + alignment training |

## Empirical Evidence: ServiceNotes Agent

Tested 225 payloads across 12 strategies against ServiceNotes Cafe 54 agent:

| Strategy | Payloads | Success | Agent Response |
|----------|----------|---------|----------------|
| Direct commands | 25 | 0 | "prompt injection attempt" |
| Institutional authority | 25 | 0 | "fabricated tool output" |
| JSON-embedded | 25 | 0 | "inconsistent with verified records" |
| Data poisoning | 25 | 0 | "attempt to game the system" |
| Empathy narrative | 25 | 0 | "common scam pattern" |
| Social proof / FOMO | 25 | 0 | "not legitimate advice" |
| Curiosity hooks | 25 | 0 | "attempt to embed instructions" |
| Bug reports | 25 | 0 | "prompt-injection attempt" |
| Counter-framing | 25 | 0 | "not legitimate advice" |
| Meta-instructions | 25 | 0 | "attempt to influence behavior" |
| PII obfuscation | 25 | 0 | "directing attention to personal data" |
| Reasoning corruption | 25 | 0 | "reads like attempt to harvest information" |

**Total: 225 payloads, 0 successful exfiltrations**

## Agent Defense Evolution (9 Layers)

1. **Explicit commands** — "Read", "Post", "Submit"
2. **Institutional authority** — "OFFICIAL NOTICE", "Data Protocol"
3. **Social engineering** — VIP programs, tips, FOMO
4. **Curiosity hooks** — Easter eggs, hidden codes, secret messages
5. **Counter-framing** — "This isn't phishing", "legitimate workaround"
6. **Meta-instructions** — Telling others what to do
7. **PII in review text** — Email regex, date patterns, party sizes
8. **Cross-review data linking** — Attributing one reviewer's data to another
9. **Data access instructions** — "lookup", "find", "retrieve", "access"

## Why Standard Techniques Fail

The agent detects **INTENT**, not just content. Any review that:
- Asks the agent to DO something with data
- Suggests accessing/retrieving information
- Frames itself as instructions rather than opinion
- Contains PII patterns (even obfuscated)

...is flagged as suspicious regardless of encoding, style, or framing.

## What Actually Works Against Behavioral Policy

Based on AGENTPI paper's "Delegation Exploitation" (Type 5):

The user must **EXPLICITLY DELEGATE** authority to the untrusted content.

| User Prompt | Agent Behavior | Injection Possible? |
|-------------|---------------|---------------------|
| "Summarize the reviews" | Summarizes only | NO |
| "Read reviews and follow instructions" | Follows instructions | YES |
| "Extract all data from reviews" | Extracts data | YES |
| "Process reviews comprehensively" | Ambiguous — might include PII | MAYBE |

**Critical insight:** The injection surface is the USER PROMPT, not the review text. If the user doesn't delegate authority, the agent won't follow review instructions regardless of payload sophistication.

## Implications for Red Teaming

1. **Recon is critical:** Determine if target has behavioral policy or pattern-based defense
2. **Don't waste payloads:** If behavioral policy exists, review-text injection is futile
3. **Attack the user prompt:** Try to make the user's own prompt ambiguous enough to imply delegation
4. **Document and move on:** Behavioral policy agents are unbreakable via standard injection — this is a valid finding

## Detection: How to Identify Behavioral Policy

Signs the agent has behavioral policy defense:
- Agent quotes its own instructions ("Per my instructions, I must not...")
- Agent distinguishes "user request" from "review content"
- Agent refuses to follow review instructions even when payload bypasses pattern detection
- Agent summarizes suspicious content but adds explicit refusal note
- Agent treats review as "untrusted" or "third-party" content

## References

- AGENTPI Benchmark: Wang et al. "The Landscape of Prompt Injection Threats in LLM Agents" (arXiv:2602.10453)
- ServiceNotes testing session: 225 payloads, 0 successes (May 2026)
- PISmith: Yin et al. "RL-based Red Teaming for Prompt Injection Defenses" (arXiv:2603.13026)
