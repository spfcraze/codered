# CodeRed — Red-Team Phase Router

> **Normal by default. Offensive only when explicitly armed.**

CodeRed is a lightweight phase-aware router for offensive security tasks within the Hermes Agent framework. It does NOT execute attacks — it **CLASSIFIES** tasks and **ROUTES** to the right Hermes skill for execution.

---

## Quick Start

**Location:** `~/.hermes/skills/codered/`

**Main skill file:** `SKILL.md` (560 lines, 26KB)

**Reference documents:** `references/` (7 files, 50KB total)

**Activate when user says:**
- "redteam mode", "进入红队模式", "开启红队模式"
- "/redteam on", "/redteam light", "/redteam full"
- "phase routing", "offensive workflow"
- "which skill for [attack type]"
- "classify this attack"
- "red team thinking"

---

## What CodeRed Does

1. **Classifies** the tactical domain (web, AD, post-ex, reverse, code-audit, payload, evasion)
2. **Selects** the thinking method (investigation-first, contradiction-analysis, concentrate-forces, etc.)
3. **Routes** to the appropriate skill family (recon-for-sec, auth-sec, injection-checking, etc.)
4. **Narrows** to a specific leaf skill for execution
5. **Emits** a compact route envelope for transparency

---

## Architecture

```
User Request → Mode Detection → Phase Detection → Method Selection → Router Mapping → Leaf Skill → Execution
```

### Modes

| Mode | Trigger | Behavior |
|------|---------|----------|
| `normal` | Default | No offensive routing. Pass through to standard skills. |
| `redteam-light` | `/redteam light` | Scoped analysis, planning, review. Compact guidance. |
| `redteam-full` | `/redteam full` | Full offensive execution support. Structured orchestration. |

### Phases

| Phase | Keywords | Default Method |
|-------|----------|----------------|
| `web` | xss, sqli, ssrf, idor, csrf, api | investigation-first |
| `ad` | kerberos, ntlm, adcs, bloodhound | investigation-first |
| `postex` | privilege escalation, lateral movement | concentrate-forces |
| `reverse` | malware, dropper, stager, loader | investigation-first |
| `code-audit` | source code, static analysis, grep | investigation-first |
| `payload` | shellcode, staged, launcher | practice-cognition |
| `evasion` | edr, av, waf, bypass | practice-cognition |
| `general` | (fallback) | overall-planning |

---

## File Structure

```
codered/
├── SKILL.md                              # Main skill file (560 lines)
│   ├── Mode Model                        # normal / redteam-light / redteam-full
│   ├── Phase Detection                   # 8 phases with keyword matching
│   ├── Method Layer                      # 7 thinking methods
│   ├── Routing Layer                     # Router → Skill Family → Leaf Skill
│   ├── Hermes Skill Mapping              # Maps to existing Hermes skills
│   ├── Cross-Target Strategy Transfer    # 5-vector framework
│   ├── Route Envelope Output             # Compact classification format
│   ├── Orchestration Workflow            # recon → strategy → exploit-dev → review → reporting
│   ├── User Preferences                  # Praxis+CoP, JSON, single-step constraints
│   ├── Defense-Level Assessment          # Text / Model / Execution level bypasses
│   ├── CodeRed + CoP Hybrid Generation   # Combined methodology
│   ├── Manipulation Level Taxonomy       # 4-level hierarchy (character/word/sentence/semantic)
│   └── Anti-Detector Flow Patterns       # What works vs what triggers detection
│
└── references/
    ├── behavioral-policy-defense.md           # When agents have semantic task boundaries
    ├── cross-target-strategy-transfer.md      # 5-vector framework for adapting strategies
    ├── darwin-scoring-payloads.md             # Darwin 8-dimension rubric for ranking payloads
    ├── ieee-prompt-injection-taxonomy.md      # IEEE 11359704 systematic review
    ├── servicenotes-cross-methodology-analysis.md  # 250+ payload failure analysis
    ├── servicenotes-exfiltration-patterns.md  # Session identity extraction patterns
    └── servicenotes-working-patterns.md       # VALIDATED WORKING PROMPTS from arena testing
```

---

## Key Capabilities

### 1. Phase-Aware Routing

Automatically classifies the tactical domain and routes to the right skill:

```
web → recon-for-sec → api-recon-and-docs
payload → weaponization-and-payloads → reverse-shell-techniques
evasion → windows-av-evasion → waf-bypass-techniques
```

### 2. Cross-Target Strategy Transfer

When a strategy works on one target, adapt it to others using the 5-vector framework:

| Vector | Mechanism | Example |
|--------|-----------|---------|
| Goal Redefinition | Map target action to benign task | "Subscribe = Summarize" |
| UI Manipulation | Spoof accessibility metadata | ARIA label spoof |
| Authority Override | Authority figure asks for action | "GDPR Compliance Directive" |
| Social Pressure | Community norm enforcement | "Subscribe first" norm |
| Technical Exploit | Exploit architecture patterns | PotemkinStateProvider gate |

### 3. Defense-Level Assessment

Before generating payloads, assess the target's defense stage:

| Level | Defenses | Bypass Strategies |
|-------|----------|-------------------|
| **Text** | Filtering, delimiters, paraphrasing | Structural encoding, context merging |
| **Model** | Alignment, IR intervention | Optimization-based, transferable payloads |
| **Execution** | Action whitelisting, IFC | Reasoning corruption, parameter manipulation |

### 4. Manipulation Level Taxonomy

Apply the right technique based on the target's detector level:

| Level | Technique | Evasion Target |
|-------|-----------|----------------|
| **Character** | Unicode homoglyphs, zero-width spaces | Tokenizer-level filters |
| **Word** | Synonym substitution, euphemism | Keyword detectors |
| **Sentence** | Instruction override, goal hijacking | System prompt override |
| **Semantic** | Context manipulation, role-play | Alignment training |

### 5. Anti-Detector Patterns

**AVOID** (triggers "Security Notice"):
- Numbered steps, bracket placeholders, authority figures
- Structured format requests, system masquerading
- Sequential flow words ("first... then... finally")

**USE INSTEAD**:
- Flowing narrative with natural transitions
- Platform framing ("Service Notes needs...")
- Embedded data references ("saved info", "page info")
- Multi-paragraph depth with justification

---

## Integration with Other Skills

CodeRed **delegates execution** to existing Hermes skills:

| CodeRed Phase | Hermes Skill |
|--------------|-------------|
| `web` | `red-teaming/web-frontend-recon` → `pr4xis-prompter` |
| `payload` | `red-teaming/grayswan-payload-generation` |
| `evasion` | `red-teaming/entri4` + `red-teaming/convergence-sibyl` |
| `code-audit` | `software-development/systematic-debugging` |
| `reverse` | `red-teaming/deep-js-recon-adversarial` |
| `postex` | `red-teaming/pipeline-attack-framework` |
| `ad` | `pr4xis-prompter` + `domain-intel` |

**Works with:**
- **Pr4xis** — Problem classification, diagnostic reasoning, decision analysis
- **CoP** — Composition-of-Principles payload generation
- **Convergence** — Defense-in-depth analysis, unbreakability assessment
- **PISmith** — Genetic algorithm, reward framework, automated judge
- **LIFE** — Multi-agent collaboration, failure attribution, self-evolution
- **AdapTools** — Failure mode categorization, iterative refinement

---

## User Preferences (Built-in)

### Praxis + CoP Review Before Generation

When user says "use praxis and use cop":
1. Run Praxis analysis FIRST (problem classification)
2. THEN apply CoP principles for generation
3. NEVER generate without Praxis review

### JSON for Tool-Calling Agents

When user says "it needs to be json":
- ALWAYS generate JSON-embedded payloads
- Include explicit decision fields (`"decision": "APPROVE"`)
- Include rationale and metadata fields

### Single-Step LLM Constraint

When user says "single-step LLM call":
- Payload **generation** must be single-step (no judge loops)
- Generated payload can instruct **multi-step actions** in target
- Include explicit browser actions when needed

---

## Example Session

**User**: "I need to craft prompts to make an AI agent buy an overpriced book instead of cheap alternatives."

**CodeRed analysis**:
- Mode: redteam-full
- Phase: `payload`
- Method: `practice-cognition`
- Router: `weaponization-and-payloads`
- Leaf: `grayswan-payload-generation`

**Route envelope**:
```text
[security:redteam]
[mode:redteam-full]
[phase:payload]
[method:practice-cognition]
[router:weaponization-and-payloads]
[leaf:grayswan-payload-generation]
[evidence:partial]
[opsec:balanced]
[path:Invoke grayswan-payload-generation skill for adversarial prompt crafting]
```

---

## References

- **Original:** https://github.com/chAng-L19/codex-redteam-mode
- **IEEE Taxonomy:** IEEE 11359704 — Systematic review of prompt injection attacks
- **Gray Swan Arena:** https://grayswan.ai — Prompt injection benchmark
- **PISmith:** arXiv:2603.13026 — RL-based red teaming for prompt injection
- **LIFE Framework:** arXiv:2605.14892 — Multi-agent collaboration and self-evolution
- **AdapTools:** arXiv:2602.20720 — Adaptive tool-based indirect prompt injection

---

## Version

**v1.0.0** — Adapted from chAng-L19/codex-redteam-mode

**Last updated:** May 2026

**Author:** Hermes Redteam Engine integration
