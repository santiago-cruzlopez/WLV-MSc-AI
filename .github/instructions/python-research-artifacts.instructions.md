---
description: "Use when editing Python analysis scripts or Jupyter notebooks in this research workspace."
applyTo: ["**/*.py", "**/*.ipynb"]
---

# Python Research Artifacts

These rules cover this repository's Python and notebook conventions. Use the `python-best-practices` skill for general Python quality, performance, testing, and error-handling reviews; use the `methodology-engineer` agent for research-design decisions.

- Check the selected interpreter or notebook kernel and `environment.yml` before running code or changing dependencies. Do not assume the environment name from prose documentation.
- Keep notebook cells runnable in order from a fresh kernel; do not rely on hidden state from earlier interactive sessions.
- Keep analysis transformations traceable to their input data and material parameters. Record seeds and evaluation settings when they affect reported results.
- Preserve existing notebook outputs as research evidence unless the task requires regeneration. When regenerating them, execute the relevant analysis and report what was run.