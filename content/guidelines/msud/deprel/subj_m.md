---
title: "subj/m"
request: pattern { X -[subj/m]-> Y }
scope:
  schema: mSUD
type: doc
tags:
 - deprel
---

The relation `subj/m` is used for pronominal indices.

<conll>
# lang = Beja
# sent_id = BEJ_MV_NARR_02_farmer_002-003
# text = mhaj ʔar iːbri /
# text_en = he had three children
1	mhaj	_	NUM	NUM	_	2	mod	_	Gloss=three|RX=[NUM]|TokenType=Root
2	ʔar	_	NOUN	N	_	4	comp:obj	_	Gloss=child|RX=[N]|TokenType=Root
3	iː-	_	PRON	PNG	Gender=Masc|Number=Sing|Person=3	4	subj/m	_	Gloss=3SG.M-|RX=[PNG]-|TokenType=InflAff|highlight_dep=red
4	bri	_	VERB	V1	Aspect=Aor|VerbClass=1	0	root	_	Gloss=have\AOR|RX=[V1].[IRG]|TokenType=Root
5	/	_	PUNCT	PUNCT	_	4	punct	_	Gloss=/|TokenType=Break
</conll>