# Vision

Build a system that helps an AI agent reliably perform high-quality visual review for real product UIs.

## Problem

"Align it with the design" is too vague.

Human reviewers implicitly use:

- spacing rhythm
- alignment expectations
- visual hierarchy
- icon semantics
- state consistency
- local project conventions
- memory of previous fixes

Agents usually do not have that context unless it is made explicit.

## Desired End State

An agent should be able to:

1. inspect a page
2. identify likely visual problems
3. explain why they are problems
4. propose fixes with the right priority
5. patch code without breaking adjacent UI
6. learn the reviewer’s taste over time

## Non-Goals

- pixel-perfect image diff as the only source of truth
- fully generic design tooling without project context
- replacing designers

## Core Idea

Turn implicit visual judgment into explicit artifacts that can be reused:

- checklists
- rules
- examples
- workflow steps
- component quirks
