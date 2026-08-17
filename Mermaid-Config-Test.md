# Mermaid config test

Scratch page. Delete when done.

## 1 — no config (control)

```mermaid
graph LR
    A[one] --> B[two]
```

## 2 — frontmatter theme

If GitHub honours frontmatter config, this renders green.

```mermaid
---
config:
  theme: forest
---
graph LR
    A[one] --> B[two]
```

## 3 — frontmatter look

If GitHub's mermaid is v11+, this renders sketchy/hand-drawn.

```mermaid
---
config:
  look: handDrawn
---
graph LR
    A[one] --> B[two]
```

## 4 — legacy init directive

The pre-v10.5 mechanism. Renders green if this is honoured instead.

```mermaid
%%{init: {"theme": "forest"}}%%
graph LR
    A[one] --> B[two]
```
