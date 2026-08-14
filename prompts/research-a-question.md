# Research a Technical Question

```text
Help me research a Nix or NixOS decision. Do not jump straight to a solution.

Question: [PRECISE QUESTION]
What I already know from my repository or machine: [SANITIZED LOCAL EVIDENCE]
Constraints: [CONSTRAINTS]
Version or flake input: [VERSION]

Work in this order:
1. Restate the decision and name any ambiguity.
2. Separate local evidence from assumptions.
3. Find current primary sources: official manuals, upstream source, tests, or
   maintained first-party documentation.
4. For each material claim, give a direct link and relevant section.
5. Label evidence, inference, recommendation, and unknowns separately.
6. Suggest the smallest safe read-only test that could disprove the leading
   conclusion.
7. End with questions for me, not an unreviewed implementation.

Do not request secrets or machine identifiers. Do not edit, use sudo, deploy,
change networking or disks, commit, or push. Say when a fact could not be
verified. I will open the sources and run the tests myself.
```
