# cloudflare-deploy-rules

<!-- Logo intentionally omitted for this rule-skill; add .github/logo-*.svg later if desired. -->

<div align="center">

[![License: MIT][license-shield]][license-url]
[![Version][version-shield]][version-url]
[![Agent Skills][skills-shield]][skills-url]
[![Rule-Skill][rules-shield]][rules-url]

</div>

<div align="center">
  <a href="#the-problem">Why</a> &middot;
  <a href="#what-it-enforces">Enforces</a> &middot;
  <a href="#install">Install</a> &middot;
  <a href="https://github.com/motiful/rules-as-skills">Protocol</a>
</div>

> Hard constraints on every wrangler / Cloudflare API action — so the first deploy of the day does not hang on a proxy timeout or leak a token into git.

Standalone rule-skill, no capability counterpart required. Pair with [`rules-as-skills`](https://github.com/motiful/rules-as-skills) to activate MUST-level priority across Claude Code, Codex, Cursor, Windsurf, and OpenClaw.

---

## The Problem

Cloudflare deployment on a developer machine hits the same three failure modes over and over: `wrangler login` silently breaks behind ClashX/VPN/corporate proxies, API calls to `api.cloudflare.com` time out or return opaque 401s when a local HTTP proxy rewrites headers, and least-privilege tokens cannot list accounts directly so the account ID derivation step is forgotten. Every agent rediscovers these answers from scratch, and the fixes are not in Cloudflare's docs. This rule-skill binds the fixes to the trigger: any wrangler invocation, any `api.cloudflare.com` call, any `CLOUDFLARE_*` env edit.

## What It Enforces

**Auth**
- MUST use a scoped API Token in `CLOUDFLARE_API_TOKEN` (loaded from git-ignored `.env`)
- NEVER run `wrangler login` (OAuth breaks on proxied/VPN/CI machines)
- NEVER commit credentials; `.env` MUST be `.gitignore`d before the token lands on disk

**Proxy**
- MUST bypass local HTTP proxy on every Cloudflare API call
- `curl` → `--noproxy '*'`
- `wrangler` → prefix with `NO_PROXY="*" no_proxy="*"` (both cases required)
- NEVER assume an API failure is a credential bug until proxy bypass is verified

**Account ID**
- MUST derive from zone info when the token lacks `Account:Read`: `GET /zones?name=<domain>` → `.result[0].account.id`
- MUST persist as `CLOUDFLARE_ACCOUNT_ID` in `.env` once known
- NEVER hardcode in committed source

Full catalog, per-section rationale, and the `verify_cloudflare_environment()` EP live in [SKILL.md](SKILL.md).

## Install

```bash
npx skills add motiful/cloudflare-deploy-rules
```

**Manual registration:**

```bash
git clone https://github.com/motiful/cloudflare-deploy-rules ~/skills/cloudflare-deploy-rules

ln -sfn ~/skills/cloudflare-deploy-rules ~/.claude/skills/cloudflare-deploy-rules
ln -sfn ~/skills/cloudflare-deploy-rules ~/.agents/skills/cloudflare-deploy-rules
```

For MUST-level priority across every major coding agent, install and activate [`rules-as-skills`](https://github.com/motiful/rules-as-skills). Its meta-rule protocol treats every `-rules` suffix skill — including this one — as a hard constraint.

## Usage

This skill auto-activates. Environment-trigger description matches any of:

```text
running a wrangler command
calling api.cloudflare.com (curl / fetch / SDK)
editing CLOUDFLARE_API_TOKEN / CLOUDFLARE_ACCOUNT_ID / CLOUDFLARE_* env vars
writing or updating a Cloudflare deploy script
debugging a 401/403/ETIMEDOUT from Cloudflare
```

No explicit invocation needed. When the skill loads, it runs `verify_cloudflare_environment(action, env, files)` against the action about to execute.

## What's Inside

```text
SKILL.md        — Full constraint catalog, verify_cloudflare_environment() EP
LICENSE         — MIT
.github/
  repo-meta.yml — GitHub description + topics
```

No `references/` directory — rule-skills carry their full content in the body, by convention.

## License

MIT — See [LICENSE](LICENSE) for details.

---

Crafted with [Readme Craft](https://github.com/motiful/readme-craft)

[license-shield]: https://img.shields.io/badge/License-MIT-green.svg
[license-url]: https://github.com/motiful/cloudflare-deploy-rules/blob/main/LICENSE
[version-shield]: https://img.shields.io/badge/version-1.0-blue.svg
[version-url]: https://github.com/motiful/cloudflare-deploy-rules/releases
[skills-shield]: https://img.shields.io/badge/Agent%20Skills-compatible-DA7857?logo=anthropic
[skills-url]: https://agentskills.io
[rules-shield]: https://img.shields.io/badge/Rule--Skill-MUST%2FNEVER-red
[rules-url]: https://github.com/motiful/rules-as-skills
