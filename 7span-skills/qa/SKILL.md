---
name: qa
description: "7Span QA rules: generating test cases from user stories or acceptance criteria (frontend unit, backend unit, and QA positive, negative, edge and responsive/device cases, for web and mobile apps automated with Maestro or Appium), Playwright end-to-end tests, JMeter and k6 load and performance tests, and authorized AI red-teaming of LLM apps and agents (prompt injection, jailbreaks, OWASP LLM Top 10). Use when creating test cases, QA scenarios or test plans, writing, reviewing or debugging Playwright, JMeter or k6 tests, or security-testing an LLM app you are authorized to test."
---

# QA

How QA work is done: test case documents, end-to-end and performance test automation, and LLM security testing. Read the file that matches the task.

| Topic                  | File                                                           | Use when                                                                                                          |
| ---------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Test case generator    | [test-case-generator.md](test-case-generator.md)               | Creating test cases, QA scenarios or test plans from a user story or acceptance criteria, for web or mobile apps |
| Playwright E2E         | [playwright-e2e.md](playwright-e2e.md)                         | Writing, reviewing or debugging Playwright end-to-end tests for web apps                                          |
| JMeter load testing    | [jmeter-load-testing.md](jmeter-load-testing.md)               | Creating, reviewing or debugging JMeter test plans                                                                |
| k6 performance testing | [k6-performance-testing.md](k6-performance-testing.md)         | Writing, reviewing or debugging k6 load and performance tests                                                     |
| AI red teaming         | [ai-red-teaming-llm-attacks.md](ai-red-teaming-llm-attacks.md) | Security-testing an LLM app or AI agent you own or are authorized to test, or building payloads to test a prompt-injection detector |

## Supporting files

Some topics need more than one file. These are read only from the topic file that links them, never on their own.

| File                                                                                           | Used by        | What it is                                                     |
| ---------------------------------------------------------------------------------------------- | -------------- | -------------------------------------------------------------- |
| [references/ai-red-teaming-attack-techniques.md](references/ai-red-teaming-attack-techniques.md) | AI red teaming | Full attack technique catalog with payload templates           |
| [snippets/ai-red-teaming-llm-attacks/agent.py](snippets/ai-red-teaming-llm-attacks/agent.py)   | AI red teaming | Payload generator script (Python 3.10+, standard library only) |
| [snippets/ai-red-teaming-llm-attacks/README.md](snippets/ai-red-teaming-llm-attacks/README.md) | AI red teaming | Script install and usage notes                                 |
| [snippets/ai-red-teaming-llm-attacks/LICENSE](snippets/ai-red-teaming-llm-attacks/LICENSE)     | AI red teaming | Apache-2.0 license for the AI red teaming files                |
