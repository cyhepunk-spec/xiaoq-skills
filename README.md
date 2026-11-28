# 小Q Skills

Skills for 小Q (Xiao Q), the Manus Cue agent commanded by Merlin.
Each folder is one Manus-format Agent Skill (`SKILL.md`).

小Q is a fresh agent with no skills of its own. It learns a skill by
opening the skill's `SKILL.md` from this repo and storing it in its
long-term instructions. Formal installation into the Manus Skills
library still has to be done by hand in the Manus web UI
(Skills → + Add → Upload a skill) — 小Q cannot do that step itself.

## Skills

| Skill | What it does | Hard rule |
| --- | --- | --- |
| `xiaoq-github-pr` | Work on `cyhepunk-spec/freetoken-bots`: read code, change it on a branch, open a PR | Never push to `main`, never merge a PR |
| `xiaoq-cloudflare-read` | Read-only Cloudflare checks: zones, DNS records, Workers and Pages status | Never change anything |
| `xiaoq-clean-exit-check` | Open a login/blocked page through 小Q's clean US mobile IP and report what loads | Never enter credentials, never click login |
| `xiaoq-report` | Report every task to Merlin in three parts: Found/verified, Changed, Blocked | No vague summaries |

## Raw links (for 小Q to read)

- https://raw.githubusercontent.com/cyhepunk-spec/xiaoq-skills/main/xiaoq-github-pr/SKILL.md
- https://raw.githubusercontent.com/cyhepunk-spec/xiaoq-skills/main/xiaoq-cloudflare-read/SKILL.md
- https://raw.githubusercontent.com/cyhepunk-spec/xiaoq-skills/main/xiaoq-clean-exit-check/SKILL.md
- https://raw.githubusercontent.com/cyhepunk-spec/xiaoq-skills/main/xiaoq-report/SKILL.md

## Standing rules (apply to all four)

- Free credits only. Never buy credits, never subscribe, never buy the $9.99/month phone number, never bind a payment card.
- Default is read-only. Change nothing unless Merlin explicitly says to.
- Never touch Gmail or payments. Never share or forward credentials.
- If instructions are unclear, ask Merlin before acting. Do not guess.
- Merlin reviews every GitHub PR before it is merged.
