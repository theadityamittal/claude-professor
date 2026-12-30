---
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Help me design our payment webhook handler. Django, Celery, Redis and Postgres, 40 events a second at peak. We've credited two sellers twice. The scope is settled: only the handler and the balance update. My plan is Redis SETNX on the event id with a 24 hour expiry, then a Celery task updates the balance, so each payment is counted exactly once. What do you think of that plan?
