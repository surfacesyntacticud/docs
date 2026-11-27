---
title: Validation template
request: |
  pattern { X -[1=subj]-> X1; X -[1=subj]-> X2; X1 << X2; }
  without { X -[subj@expl]-> X1}
  without { X -[subj@expl]-> X2}
scope:
  schema: SUD
  lang: zh           # remove this line for universal construction
level: warning       # use `warning` or `error`
type: valid
tags:
  - template
---

Describe here the validation page.