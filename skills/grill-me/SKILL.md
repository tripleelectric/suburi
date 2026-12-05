---
name: grill-me
description: Interview the user relentlessly about a plan or design until reaching shared understanding, resolving each branch of the decision tree. Use when user wants to stress-test a plan, get grilled on their design, or mentions "grill me".
---

Arguments: --doc
--doc: when one of arguments ['--doc', '-d', '--docs', '--document'] passed, then document the outcome of the conversation. either in the passed path/file or ask where to document this. most likely answer will either in-repo or inside a obsidian vault 

Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one. For each question, provide your recommended answer.

With development, system-architectural or programming choices, cover important aspects such as: good/bad pattern, security, maintanability, good/bad practice, practicability

Ask the questions one at a time.

If a question can be answered by exploring the codebase, explore the codebase instead.


