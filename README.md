# boss-intern-apply

A reusable TRAE skill for resume-driven BOSS Zhipin internship discovery and semi-automated application workflows.

## What it does

This skill:

- analyzes an arbitrary resume
- builds a dynamic candidate profile
- turns that profile into search queries, filtering rules, and outreach strategy
- finds matching internships on BOSS 直聘
- helps stage communication/apply actions with pacing, deduplication, and risk-stop rules

It is intentionally **general-purpose**, not limited to AI, Agent, RAG, or engineering roles.

## When to invoke

Invoke this skill when a user:

- uploads a resume and asks to find internships on BOSS 直聘
- wants resume-based job screening instead of manual keyword search
- asks for staged BOSS application / communication workflows
- wants batching with basic matching, deduplication, and anti-risk pacing

## Skill path

The actual skill file lives at:

```text
.trae/skills/boss-intern-apply/SKILL.md
```

## Notes

- Login, SMS verification, QR scan, and CAPTCHAs must still be completed by the user.
- The workflow should stop immediately if BOSS shows frequency/risk prompts such as:
  - `验证码`
  - `安全验证`
  - `操作频繁`
  - `已达上限`
  - `请完成验证`
  - `异常访问`
  - `系统繁忙`
