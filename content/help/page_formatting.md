---
title: Page formatting
type: doc
---


In the infrastructure each page must be formatted with two parts:
 - the frontmatter 
 - the body

```
---
<frontmatter>
---

<body>
```

## The frontmatter

The frontmatter containts the medatada of the page (including an optional Grew request).
It is encoded in the YAML format.

The standard metadata are:

 - `title`: The title of the page and how it appears in the *Explorer* on the left
 - `tags`: A list of tags that are used to regroup pages in dedicated tags pages
 - `request`: An optional Grew request (see below for formatting request in frontmatter)
 - `scope`: The set of corpora to which the pebble is related to (in terms of `schema` and/or `lang`)
 - `type`: the type of page. The value can be `doc` or `valid`
 - `level` (only for validation page). The value can be `error` or `warning`

Note that you can start using a template page, with a prefilled frontmatter

## Formatting the Grew request in frontmatter

### One line request
If the request is written on one line, it can be like this

```yaml
request: pattern { X -[mod:clf]-> Y }
```

### Multi-line request
It the request is more complex, it is useful to write it on several lines.
In YAML, this is done by putting a pipe symbol `|` on the request line and putting each line of the request below, with at least one whitespace at the begining of the line.

For example:
```yaml
request: |
  pattern { X -[1=subj]-> X1; X -[1=subj]-> X2; X1 << X2; }
  without { X -[subj@expl]-> X1}
  without { X -[subj@expl]-> X2}
```