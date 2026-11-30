---
title: "comp:aux/m"
request: pattern { X -[comp:aux/m]-> Y }
scope:
  schema: mSUD
type: doc
tags:
 - deprel
---

The `comp:aux/m` relation is used for TAM markers

<conll>
# lang = Bokota
# sent_id = SAB-TXT-AN-00000-01_09-09
# text = che chiu.
# text_en = They came.
1	che	che	PRON	_	_	2	subj	_	GE=[1/2/3PL]|Gloss=1/2/3PL|RX=[PRO]
2	chi	chi	VERB	_	_	3	comp:aux/m	_	GE=come|Gloss=come|RX=[VI]|highlight_dep=red
3	-u	_	AUX	_	_	0	root	_	GE=[PST]|Gloss=-PST|RX=[V:ANY]
4	.	_	PUNCT	_	_	3	punct	_	Gloss=.
</conll>

Note that in this case, the suffix is the head of the dependency relation because it's the `AUX` which controls the distribution.


<conll>
# lang = Beja
# sent_id = BEJ_MV_NARR_14_sijadok_241-242
# text = rajjh -am -eːn //
# phonetic_text = rajjhameːn //
# text_en = They are happy.
1	rajjh	_	VERB	V2	VerbClass=2	2	comp:aux/m	_	Gloss=calm_down|RX=[V2]|TokenType=Root|highlight_dep=red
2	-am	_	AUX	V2	VerbClass=2	0	root	_	DerPos=VERB|Gloss=-MID|RX=-[V2].[DER]|TokenType=DerAff
3	-eːn	_	PRON	TAM.PNG	Aspect=Imp|Number=Plur|Person=3	2	subj/m	_	Gloss=-IPFV.3PL|RX=-[TAM].[PNG]|TokenType=InflAff
4	//	_	PUNCT	PUNCT	_	2	punct	_	Gloss=PUNCT|RX=[PUNCT]|TokenType=Break
</conll>

> [!note]
> In the Beja version 2.19, the annotation is different (`comp/m` instead of `comp:aux/m`).
> This new annotation is avaible in the current data and will be in the next version.
