# 7CS077/UZ1: Dissertation Workspace

Main working directory for the MSc AI dissertation (University of Wolverhampton). Supervisor: Dr Vahid Rafe.

## Current contents

| File | What it is |
|------|------------|
| `7CS077_Proposal_Option_1_ML_Value_Portfolio.docx` | Option 1 proposal: learned quality-value ranking with a regime-aware cash overlay (offline walk-forward backtest). |
| `7CS077_Proposal_Option_2_AIOps_Assistant.docx` | Option 2 proposal: tool-grounded LLM assistant for network diagnosis and change-impact prediction on Zabbix 8.0 (lab only). |

Both proposals follow the 7CS077 proposal brief (1,000 words ± 10%), the rubric in `../Dissertation_Module_Docs/7CS077_Draft_Proposal.md`, and the Category 0 ethics requirement. Earlier drafts are kept in `../Proposal_Options/`.

## Status

- [ ] Choose one option with the supervisor.
- [ ] Submit the Ethical Considerations Form for the chosen option.
- [ ] Run the Week 3 feasibility gate (data access for Option 1; hardware, CML-Free and local LLM for Option 2).

## Suggested layout for future work

Create these folders as the project progresses. The names match the path rules in `.github/instructions/`.

```
Dissertation_Workspace/
├── literature-notes/   # one Markdown record per source (literature-notes.instructions.md)
├── chapters/           # chapter drafts, e.g. 01_chapter_introduction.md (thesis-chapters.instructions.md)
├── artefact/           # Python code and notebooks (python-research-artifacts.instructions.md)
├── results/            # frozen evaluation outputs, seeds and settings
└── submissions/        # files submitted to the Canvas portals
```

## Conventions

- Harvard referencing; never add a source detail that has not been checked against the source.
- Record model versions, prompts, seeds and data versions for every reported result.
- No client telemetry, configurations, credentials or personal data in this repository.
