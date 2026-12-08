---
name: devops
description: "DevOps rules for 7Span projects: domain and subdomain setup for each environment (root domain per environment, apps on subdomains). Use when setting up or changing deployment, hosting, domains, subdomains, CI/CD, environments or infrastructure."
---

# DevOps

## Domains and Subdomains

Use when setting up domains and subdomains for deployments.

1. Always define a root domain for every environment.
2. Create each deployment as a subdomain on top of its environment's root domain.

Example: root domains

| Environment | Root domain     |
| ----------- | --------------- |
| Production  | `vepaar.com`    |
| QA          | `qa.vepaar.com` |

Example: deployments on top of the root domains

| Domain              | Environment | Deployment        |
| ------------------- | ----------- | ----------------- |
| `vepaar.com`        | Production  | Marketing website |
| `qa.vepaar.com`     | QA          | Marketing website |
| `app.vepaar.com`    | Production  | App with login    |
| `app.qa.vepaar.com` | QA          | App with login    |
| `api.vepaar.com`    | Production  | API               |
| `api.qa.vepaar.com` | QA          | API               |
