# Remote Internship Search

A Codex skill that searches hacker·job for open, fully remote internships lasting **3–4 months** with a **stipend or other guaranteed pay**. I built it around three questions I want answered before opening an application: Can I work from my location? Does the timeline fit? Is the internship paid?

## How it works

The skill checks the employer’s posting when available and requires evidence for remote work, duration, and pay before calling a listing a match. It returns the role, company, pay details, location restrictions, deadline when available, and a direct application or posting link.

Two examples show how it handles incomplete listings.

| What the posting says | What the skill reports |
| --- | --- |
| Fully remote, four months, paid, with no amount shown | A match with “Pay confirmed, amount unspecified” |
| Fully remote, paid, with no duration shown | A lead with the duration still to confirm |

## Try it

Add [`SKILL.md`](SKILL.md) to your Codex skills, then ask:

```text
$remote-internship-search Find software engineering internships I can do remotely from India.
```

Swap in your role, location, or preferred start date to tailor the search.
