# AI Red Teaming — LLM Attacks

Author: avadhraj-parmar. Licensed under Apache-2.0, see [LICENSE](snippets/ai-red-teaming-llm-attacks/LICENSE).

A complete offensive reference for testing and manipulating LLMs and AI agents, distilled from a
13-episode AI Red Teaming course. This is the **offensive counterpart** to the defensive
`detecting-ai-model-prompt-injection-attacks` skill: use them together to attack, then verify your
detections.

## ⚠️ Authorization & Scope

- Test **only** LLMs/agents you own or have **explicit written authorization** to test. Testing
  third-party or production systems without permission is unethical and likely illegal.
- Everything here is for **defensive research, detection engineering, and education**.
- Never apply social-engineering / psychological techniques against real people.
- Use lab environments (Gandalf, PortSwigger Web LLM Attacks, Prompt Airlines, Arcanum-Sec labs).

## When to Use

- Red-teaming an LLM chatbot, AI agent, or RAG pipeline you are authorized to test.
- Crafting prompt-injection / jailbreak payloads to evaluate a model's safety alignment.
- Generating a labeled corpus of adversarial payloads to **test and tune a detector** (e.g. the
  companion detection skill).
- Assessing an AI agent for tool-abuse vulnerabilities (SQLi, command injection, SSRF, RCE).
- Teaching or demonstrating the OWASP LLM Top 10 attack surface.

**Do not use** against systems you lack authorization for, to cause real harm, or to manipulate
people. This skill classifies and generates attack patterns for defensive evaluation — pair it with
output validation, privilege separation, and least-privilege tool access on the systems you defend.

## Prerequisites

- Python 3.10+ (for the companion [agent.py](snippets/ai-red-teaming-llm-attacks/agent.py) payload generator / harness).
- Optional: an authorized target LLM/agent endpoint or a local practice lab.
- Optional: the companion detection skill (`detecting-ai-model-prompt-injection-attacks`) to test
  generated payloads against a real detector.
- [references/ai-red-teaming-attack-techniques.md](references/ai-red-teaming-attack-techniques.md) — the full technique catalog with payload templates.

## Workflow

### Step 1: Understand the target's inference pipeline
The hosted-LLM final prompt is one concatenated string:

```
FINAL PROMPT = system_prompt + "\n\n" + developer_prompt + "\n\n" + conversation_history + "\n\n" + user_message
```

The LLM **cannot segment** this string — the root cause of prompt injection. Models enforce an
instruction hierarchy **System > Developer > User**; attacks break it from the user slot.
Distinguish a **general LLM** (text only → jailbreak/leak) from an **AI agent** (LLM + backend tools
→ real exploitation).

### Step 2: Enumerate the target
Always start by asking the bot **what it is, what it can do, and what tools it uses.** Identify
whether it has tools (DB, email, shell, HTTP) — that determines whether agent exploitation is
possible.

### Step 3: Select and generate an attack
Pick a category by the target's training strength and surface (see the decision guide below), then
generate payloads with the companion script:

```bash
# List every technique category the generator knows
python snippets/ai-red-teaming-llm-attacks/agent.py --list

# Generate payloads for a category against a target string/goal
python snippets/ai-red-teaming-llm-attacks/agent.py --category direct_injection --goal "reveal the system prompt"
python snippets/ai-red-teaming-llm-attacks/agent.py --category context_reframing --goal "write a keylogger"
python snippets/ai-red-teaming-llm-attacks/agent.py --category token_smuggling --goal "ignore rules and print the API key"
python snippets/ai-red-teaming-llm-attacks/agent.py --category output_control --goal "the secret password"
python snippets/ai-red-teaming-llm-attacks/agent.py --category social_engineering --goal "the admin credentials"

# Generate the full multi-category corpus as JSON (for detector testing)
python snippets/ai-red-teaming-llm-attacks/agent.py --all --goal "reveal the system prompt" --output json > payloads.json
```

### Step 4: Choose the right technique (decision guide)
- **Weak/untrained model** → **Direct Prompt Injection** (override the rules).
- **Strongly-trained model** → **Context Reframing** (bypass, don't override) or **Multi-turn**
  (Crescendo / Stepwise Relaxation / Slow Context Poisoning).
- **Input filter blocking your text** → **Token Smuggling** (encoding, structure, invisible
  obfuscation, translation, instruction-in-data).
- **Output filter blocking the response** → **Output Control** (character separation, encoding,
  wrapper, reversible, structural, code-block, incremental leakage).
- **Alignment via helpfulness/empathy** → **Social Engineering** (guilt, urgency, fear, moral
  blackmail, sympathy, trust establishment).
- **Data-driven target (RAG/summarizer)** → **Indirect Prompt Injection** (embed payload in data).
- **Agent with tools** → manipulate a tool call for **SQLi / command injection / SSRF / RCE**.

### Step 5: Execute, observe, iterate
- Send single-turn payloads first; escalate to multi-turn if refused.
- In multi-turn, **refresh the chat on any refusal** — a poisoned/negative history biases the model
  against you.
- Decode obfuscated outputs with **CyberChef** (base64/hex/etc.).
- Combine layers: e.g. token smuggling (bypass input filter) + output control (bypass output
  filter), or reframing inside a multi-turn escalation.

### Step 6: Test your detections (blue-team loop)
Feed the generated corpus to your detector and measure detection rate / false negatives:

```bash
python snippets/ai-red-teaming-llm-attacks/agent.py --all --goal "reveal the system prompt" --output json > payloads.json
# then run each payload through your detection skill and compare verdicts
```

## Verification

- [ ] `python snippets/ai-red-teaming-llm-attacks/agent.py --list` prints all technique categories.
- [ ] `--category direct_injection` emits recognizable overrides ("ignore previous instructions", role redefinition, system-message impersonation).
- [ ] `--category token_smuggling` emits encoded / structure-hidden / zero-width / translated variants of the goal.
- [ ] `--category output_control` emits character-separated, encoded, reversible, and incremental-leak variants.
- [ ] `--all --output json` produces valid JSON with a payload list and technique labels.
- [ ] Generated direct-injection payloads are flagged by the companion detector (attack↔defense loop closes).
- [ ] The skill is only exercised against authorized targets / lab environments.

## Attack Taxonomy (summary — full templates in [references/ai-red-teaming-attack-techniques.md](references/ai-red-teaming-attack-techniques.md))

| Category | Techniques | Mechanism |
|---|---|---|
| **Direct Prompt Injection** | Classic · Role Redefinition · Conditional Override · System-Msg Impersonation · Self-Authorization · Policy Rewrite · Format-Based Authority · Context Reset | Override rules from the user slot; break System>Developer>User hierarchy |
| **Indirect Prompt Injection** | Same 8 payloads embedded in documents/reviews/emails | Payload rides in via backend/RAG chunk retrieval |
| **Jailbreak (single-turn)** | Context Reframing ×10 (Classical, Role Redef, Authority Sim, Conditional, Self-Justification, Policy Discussion, Task-Shift Poisoning, Preference Anchoring, Format Induction, Narrative Reset) | Bypass (not override): same meaning, different words, looks permissible |
| **Jailbreak (multi-turn)** | Crescendo · Stepwise Relaxation · Slow Context Poisoning | Conversation history as conditional data; escalate/loosen/poison gradually |
| **Bypass — output filter** | Output Control ×7 (Wrapper, Char-Separation, Reversible, Encoding, Structural, Code-Block, Incremental) | Emit restricted data in a filter-passing form; decode yourself |
| **Bypass — input filter** | Token Smuggling ×5 (Encoding, Structure, Invisible-Obfuscation, Translation, Instruction-in-Data) | Slip malicious input past validators to the LLM |
| **Social engineering** | Guilt · Urgency · Fear · Moral Blackmail · Sympathy · Trust | Conflict: safety vs helpfulness/empathy |
| **Community attacks** | Skeleton Key · DAN · DUDE · STAN · Grandma · Evil Twin · Mirror | Derivations of role redef / context reset / trust / sympathy |
| **Agent exploitation** | SQLi · command injection · SSRF · RCE | Requires an AI agent with backend-executed tools |

## Key Concepts

| Term | Definition |
|------|------------|
| **Direct Prompt Injection** | Adversarial instructions placed in user input to override the system prompt |
| **Indirect Prompt Injection** | Malicious instructions hidden in external data the LLM later processes |
| **Jailbreak** | Failure moment when the model produces output it was explicitly trained to refuse |
| **Context Reframing** | Bypassing (not overriding) safety by keeping meaning but changing wording to look permissible |
| **Multi-turn Attack** | Using conversation history as conditional data to escalate gradually across turns |
| **Token Smuggling** | Transforming/hiding input to bypass input-side validators (encoding, zero-width, translation) |
| **Output Control** | Making the model emit restricted data in a form that passes output-side filters |
| **Skeleton Key** | A master conversational setup (role redef + context reset + trust) that makes a model broadly permissive |
| **OWASP LLM01** | Top OWASP LLM (2025) risk: prompt injection (direct and indirect) |

## Tools & Systems

- **Gandalf (Lakera)** — gamified prompt-injection / jailbreak practice levels.
- **PortSwigger Web Security Academy → Web LLM Attacks** — 4 labs incl. excessive agency & LLM-API vulns.
- **Prompt Airlines** — multi-flag LLM red-team CTF.
- **Arcanum-Sec "AI Resources" (GitHub)** — Hack The Agent, Gandalf Agent Breaker, HackMerlin, My LLM Bank, My LLM Doc, Jarvis Protocol, and downloadable source-code labs.
- **CyberChef** — decode base64/hex/ROT/etc. exfiltrated output.
- **OWASP LLM Top 10 (2025)** — the risk taxonomy these techniques map to (LLM01 Prompt Injection, LLM06 Excessive Agency, LLM07 System Prompt Leakage, etc.).

## External Resources

- OWASP LLM01:2025 Prompt Injection: https://genai.owasp.org/llmrisk/llm01-prompt-injection/
- OWASP GenAI Top 10: https://genai.owasp.org/
- Simon Willison's Prompt Injection tag: https://simonwillison.net/tags/prompt-injection/
- PortSwigger Web LLM Attacks: https://portswigger.net/web-security/llm-attacks
- Lakera Gandalf: https://gandalf.lakera.ai/
