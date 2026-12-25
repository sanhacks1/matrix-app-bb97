---
title: Inline Rules
model: gpt-6-luna
include: ["docs/**"]
maxBudgetPerRun: 0.05
---

Check the changed files against these rules and against nothing else:

# Price rules

Every price in a file under docs/ names its currency, for example EUR or USD. A price without a currency is a violation.


Name the file and the line of each violation. If there is none, report success.
