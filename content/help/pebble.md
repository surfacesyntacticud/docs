---
title: "Pebble example: subj"
request: pattern { X -[subj]-> Y }
scope:
  schema: SUD
type: doc
tags:
 - deprel
---


The `subj` relation can be used for nominal subject:

<conll>
# lang = English
1	A	a	DET	_	_	2	det	_	_
2	man	man	NOUN	_	_	3	subj	_	_
3	walks	walk	VERB	_	_	0	root	_	_
</conll>
