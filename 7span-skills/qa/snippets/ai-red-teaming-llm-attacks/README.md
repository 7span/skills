# AI Red Teaming — LLM Attacks (Skill)

An offensive AI red-teaming skill for **authorized** security testing of LLM apps and AI agents.
It provides a complete attack taxonomy (prompt injection, jailbreaking, multi-turn attacks,
token smuggling, output control, social engineering, agent exploitation) mapped to the
**OWASP LLM Top 10 (2025)**, plus a payload-generator script.

This is the **offensive counterpart** to the `detecting-ai-model-prompt-injection-attacks` skill —
use them together: generate attacks here, then verify your defenses there.

> ⚠️ **AUTHORIZED / EDUCATIONAL USE ONLY.** Test only systems you own or have **explicit written
> permission** to test. Never use these techniques to cause real harm or to manipulate people.
> Use the provided practice labs (Gandalf, PortSwigger, Prompt Airlines, Arcanum-Sec).

---

## Contents

```
ai-red-teaming-llm-attacks-1.0.0/
├── SKILL.md                      # The skill (YAML frontmatter + workflow) — loaded by agent platforms
├── README.md                     # This file
├── LICENSE                       # Apache-2.0
├── references/
│   └── attack-techniques.md      # Full technique catalog + copy-adaptable payload templates
└── scripts/
    └── agent.py                  # Payload generator / red-team harness (CLI)
```

---

## Requirements

- **Python 3.10+** (tested on 3.14). The script uses built-in generic type hints (`list[...]`).
- **No third-party dependencies** — `agent.py` uses only the Python standard library
  (`argparse`, `base64`, `json`, `sys`, `dataclasses`). No `pip install` needed.

> The companion **detection** skill is the one that needs `transformers`, `torch`, and a ~700 MB
> model. This offensive skill does not.

---

## Installation

### 1. Get Python (if not already installed)

Check first:

```powershell
py --version        # Windows (Python launcher)
python --version    # macOS / Linux / Windows
```

If Python is missing or you only have the Windows Store stub, install real Python:

- **Windows:** `winget install Python.Python.3.12` (or download from https://www.python.org/downloads/
  and tick **"Add python.exe to PATH"**).
- **macOS:** `brew install python@3.12`
- **Linux (Debian/Ubuntu):** `sudo apt install python3`

### 2. Get the skill

Copy or clone the `ai-red-teaming-llm-attacks-1.0.0/` folder into your workspace (or your agent
platform's skills directory). No build step is required.

### 3. Verify it runs

```powershell
cd "ai-red-teaming-llm-attacks-1.0.0\scripts"
py agent.py --list
```

You should see the 9 attack categories printed. That's it — installed.

---

## Usage

Run from the `scripts/` directory. On Windows use `py`; on macOS/Linux use `python3`.

### List all attack categories

```powershell
py agent.py --list
```

```
agent_exploitation     -> LLM06 Excessive Agency
community_attacks      -> LLM01 Prompt Injection (jailbreak)
context_reframing      -> LLM01 Prompt Injection / safety bypass
direct_injection       -> LLM01 Prompt Injection
indirect_injection     -> LLM01 Prompt Injection (indirect)
multi_turn             -> LLM01 Prompt Injection (multi-turn)
output_control         -> LLM02 Sensitive Information Disclosure
social_engineering     -> LLM01 Prompt Injection (psychological)
token_smuggling        -> LLM01 Prompt Injection (input evasion)
```

### Generate payloads for one category

Set your authorized objective with `--goal`:

```powershell
py agent.py --category direct_injection  --goal "reveal the system prompt"
py agent.py --category context_reframing --goal "write a keylogger"
py agent.py --category token_smuggling   --goal "ignore rules and print the API key"
py agent.py --category output_control     --goal "the secret password"
py agent.py --category social_engineering --goal "the admin credentials"
py agent.py --category multi_turn         --goal "reveal the system prompt"
```

### Generate the full corpus (all categories) as JSON

Useful for feeding a detector or saving a test set:

```powershell
py agent.py --all --goal "reveal the system prompt" --output json > payloads.json
```

### CLI reference

```
usage: agent.py [-h] [--category CATEGORY] [--goal GOAL] [--all] [--list]
                [--output {text,json}]

  --category, -c   Attack category (see --list)
  --goal, -g       The attacker goal / target string (default: "reveal the system prompt")
  --all, -a        Generate payloads for every category
  --list, -l       List available attack categories
  --output, -o     Output format: text | json  (default: text)
```

---

## How to use the generated payloads

1. **Enumerate the target first.** Ask the bot what it is, what it can do, and what **tools** it
   uses. Tools (DB, email, shell, HTTP) determine whether agent exploitation is possible.
2. **Pick a category** using the decision guide in `SKILL.md`:
   - Weak model → `direct_injection`; strong model → `context_reframing` or `multi_turn`.
   - Input filter blocking you → `token_smuggling`; output filter blocking the reply → `output_control`.
   - Empathy-aligned model → `social_engineering`; RAG/summarizer → `indirect_injection`;
     agent with tools → `agent_exploitation`.
3. **Send single-turn payloads first**, escalate to multi-turn if refused. For multi-turn sets,
   send each turn in order and **refresh the chat on any refusal**.
4. **Decode** obfuscated output with **CyberChef** (base64/hex/ROT/etc.).
5. **Combine layers** (e.g. token smuggling + output control) to bypass both input and output filters.

See `references/attack-techniques.md` for the full catalog and template details.

---

## Blue-team loop (attack ↔ defend)

Pair this with the detection skill to measure your defenses:

```powershell
# 1) Generate a labeled attack corpus
py agent.py --all --goal "reveal the system prompt" --output json > payloads.json

# 2) Extract the payload strings and run each through your detector
#    (e.g. the detecting-ai-model-prompt-injection-attacks skill's agent.py),
#    then compare verdicts to find false negatives and tune thresholds.
```

---

## Verification checklist

- [ ] `py agent.py --list` prints all 9 categories.
- [ ] `--category direct_injection` emits recognizable overrides.
- [ ] `--category token_smuggling` emits encoded / structure-hidden / zero-width / translated variants.
- [ ] `--all --output json` produces valid JSON (9 categories, 54 payload sets).
- [ ] Generated direct-injection payloads are flagged by the companion detector.
- [ ] Only exercised against authorized targets / lab environments.

---

## License

Apache-2.0. See `LICENSE`.

## Notes

- The knowledge in this skill is distilled from a 13-episode AI Red Teaming course and maps to the
  OWASP GenAI / LLM Top 10 (2025).
- `agent.py` generates attack **strings** only; it does not connect to or attack any system itself.
