# DIKWP LearnPath OS

Created by Yucong Duan (段玉聪).

DIKWP LearnPath OS is an open-source, offline-first personalized education system for learner-centered planning, formative evidence ledgers, concept mastery maps, misconception discovery, teacher handoff notes, family learning briefs, and equitable learning pathways.

It is not an automated grading, admissions, ranking, surveillance, proctoring, or high-stakes decision system. It is designed as a pre-decision semantic support layer for learners, teachers, tutors, families, schools, NGOs, and community education programs.

## Core idea

Most AI education tools promise personalization but often optimize the wrong object: speed of answer, output fluency, or automated scoring. LearnPath OS instead asks:

> What does the learner want to become capable of doing, what evidence supports the current learning model, what misconceptions remain, what constraints shape the path, and what human review is needed?

Each learner and learning event is registered as a DIKWP object:

```text
C = (D, I, K, W, P, R)
D = Data: observed work, notes, evidence, scores, reflections.
I = Information: concept relationships, gaps, dependencies, context.
K = Knowledge: prerequisite structure, pedagogy, mastery patterns.
W = Wisdom: fairness, wellbeing, privacy, access, human review boundaries.
P = Purpose: learner goals, time horizon, values, constraints, feedback.
R = Reliability: evidence strength, uncertainty, recency, residuals, kill conditions.
```

## What it produces

- `personalized_learning_report.json`
- `learner_model_ledger.json`
- `concept_mastery_matrix.csv`
- `learning_path_plan.json`
- `teacher_handoff.md`
- `family_learning_brief.md`
- `equity_access_report.json`
- `recommendations.md`

## Install

```bash
pip install -e .
```

## Run the demo

```bash
learnpath analyze examples/sample_learner_profile.json --out outputs/demo
learnpath batch examples/sample_class_batch.json --out outputs/demo/batch
learnpath static-audit src --out outputs/demo/static_boundary_audit_report.json
```

## Optional local UI

```bash
pip install -e .[app]
streamlit run src/dikwp_learnpath/app.py
```

## Non-negotiable boundaries

Do not use this tool to automatically admit, exclude, rank, punish, track, profile, or discipline learners. Do not use it as an automated special education diagnosis, disability classifier, mental health diagnosis, biometric or proctoring system. Do not share learner data without consent and legitimate educational need.

Use it to support learning conversations, not to replace teachers, students, families, or professional assessment.
