---
title: CpdPos
request: pattern { X [CpdPos] }
scope:
  schema: mSUD
type: doc
tags:
  - feature
---


# POS for composition

Compounds are words composed by the combination of two or more roots.
In most cases, it is rather easy to decide which one is the head.

It can happen that the compound word has a different distribution than the head of the roots.
In this case, we assign the feature `CpdPos` to the head of the compound.

<conll>
# lang = Mandarin Chinese
# sent_id = 590
# text = 我有点饿。
# text_en = I'm a little hungry.
# translit = Wǒ yǒudiǎn è.
1	我	我	PRON	_	Person=1	4	subj	_	Gloss=1SG|SpaceAfter=No|Tone=3|Translit=wǒ
2	有	有	VERB	_	_	4	mod	_	CpdPos=ADV|SpaceAfter=No|Tone=3|Translit=yǒu|highlight=red
3	点	点	ADV	_	_	2	mod/m	_	SpaceAfter=No|Tone=3|Translit=diǎn
4	饿	饿	ADJ	_	_	0	root	_	Gloss=hungry|SpaceAfter=No|Tone=4|Translit=è
5	。	。	PUNCT	_	_	4	punct	_	SpaceAfter=No|Translit=。
</conll>