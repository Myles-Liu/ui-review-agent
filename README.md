# UI Review Agent

A side project for turning visual QA and CSS/detail review into an explicit, repeatable engineering workflow.

## Goal

Help an AI agent reliably take over front-end visual review work by converting implicit design taste into:

- review checklists
- visual rules
- bad/good examples
- component-specific notes
- structured review workflows

The target is not just "compare with design", but to make subtle UI judgment reproducible.

## Why

Visual review often fails when the instruction is only:

> align with the design draft

That hides too much implicit context:

- what matters most visually
- which differences are acceptable
- what counts as inconsistency
- which CSS details are high priority
- what historical component quirks exist

This project aims to externalize that hidden knowledge.

## Planned Structure

```text
ui-review-agent/
  README.md
  docs/
    vision.md
    workflow.md
    visual-rules.md
    review-checklist.md
    component-notes.md
    case-studies/
  examples/
  templates/
```

## First Principles

1. Visual review needs explicit standards.
2. CSS/detail review is half visual, half DOM/style forensics.
3. The agent should review before patching.
4. Repeated human corrections should be distilled into reusable rules.
5. The workflow should survive context loss and future sessions.

## Initial Deliverables

- A practical visual review checklist
- A visual rules document
- A case-study format for good/bad examples
- A workflow for tracing UI issues from screen to DOM to code
- Project-specific component notes

## Status

Bootstrap stage.
