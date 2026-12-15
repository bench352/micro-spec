# NN — <name>

Needs: NN <!-- only when a task depends on a later-numbered task -->
Estimate: ~<N> changed lines
<!-- Runtime appends: PR: #N at submit. Ruling: one-liners during AFK. -->

## Scope
<one-line goal>

## Spec
<!-- One file-change table. One row per file. The Change cell says what ships in a sentence
     and names the module or function where the name points the reader at the spot.
     Several changes in one file: bullet lines split by <br>, one fact per line.
     An endpoint or screen belongs in that cell. A flow of 3 or more hops: diagram in README Design.
     Rows state the scope; each row names what ships. -->

| File | Change |
|---|---|
| <path> | <what ships. Name the module or function.> |
| <path> | - <change one><br>- <change two> |

## Verify
- <repo verify command>
- <action → observable result, at most 3>
<!-- Last task: add one acceptance test per Deliverable. -->
