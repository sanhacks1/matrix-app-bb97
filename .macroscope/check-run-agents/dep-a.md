---
title: Blocked A
model: gpt-6-luna
include: ["**/requirements*.txt"]
maxBudgetPerRun: 0.05
---

These package versions are blocked in our company:

@/rules/blocked.md

Report every requirements file that pins a blocked version, with the file and the line. If there is none, report success.
