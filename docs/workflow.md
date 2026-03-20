# Workflow

## Default Review Flow

1. Identify the real entry point
   - Which page?
   - Which component?
   - Which user action?

2. Inspect the UI
   - screenshot
   - DOM structure
   - computed style
   - layout metrics

3. Produce a problem list before patching
   - location
   - symptom
   - reason
   - proposed fix
   - risk level

4. Trace the implementation chain if behavior/state is involved
   - trigger component
   - route/query
   - container component
   - child component
   - store/action/API

5. Patch minimally
   - prefer the smallest correct fix
   - avoid broad style regressions

6. Re-check adjacent UI
   - same component family
   - same page region
   - same interaction state

7. Clean up accidental changes
   - remove dead props
   - remove temp fields
   - remove wrong-entry edits
   - diff against master/main

## Review Output Format

For each issue:
- Location
- What is wrong
- Why it is wrong
- Suggested fix
- Priority
