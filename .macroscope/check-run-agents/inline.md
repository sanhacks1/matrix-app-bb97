---
title: Inline Rules
model: gpt-6-luna
include: ["docs/**"]
maxBudgetPerRun: 0.05
---

Check the changed files against these rules and against nothing else:

# Price rules

Prices in files under docs/ may leave the currency out. That is not a violation.


Name the file and the line of each violation. If there is none, report success.
