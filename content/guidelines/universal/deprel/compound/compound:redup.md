---
title: compound:redup
request: pattern { X -[1=compound, 2=redup]-> Y }
scope:
  schema: SUD
type: doc
tags:
 - deprel
---

The `compound:redup` is used for lexical reduplication.
 (c’est pas fou fou,  c’est très très dur)

<conll>
# lang = Zaar
# sent_id = SAY_BC_CONV_02_154-155
# text = tôː < yi ʧolak ʧolak ɓát //
# text_ortho = tôː < yi ʧolak ʧolak ɓát //
# text_en = Well, he's so good looking.
1	tôː	tòː	PART	_	PartType=Disc	3	discourse	_	Gloss=well
2	<	<	PUNCT	_	_	1	punct	_	Gloss=PUNCT
3	yi	yi	VERB	_	_	0	root	_	Gloss=be
4	ʧolak	ʧólák	ADV	_	_	3	comp:pred	_	Gloss=smooth|Ideo=Yes
5	ʧolak	ʧólák	ADV	_	_	4	compound:redup	_	Gloss=smooth|Ideo=Yes|highlight_dep=red
6	ɓát	ɓát	ADV	_	_	4	mod	_	Gloss=just|Ideo=Yes
7	//	//	PUNCT	_	_	3	punct	_	Gloss=PUNCT
</conll>