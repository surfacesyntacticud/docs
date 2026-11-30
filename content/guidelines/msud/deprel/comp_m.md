---
title: "comp/m"
request: pattern { X -[comp/m]-> Y }
scope:
  schema: mSUD
type: doc
tags:
 - deprel
---

The `comp/m` relation is used for case marking.

<conll>
# lang = Zaar
# sent_id = SAY_BC_CONV_01_227-228
# text = kə́láːswòpm ʧímtə máː //
# text_en = We shared the same class.
1	kə́lâːs	kə́lâːs	NOUN	_	Definite=Cons	3	subj	_	Gloss=class.Cons|wordform=kə́láːswòpm
2	-wopm	-wopm	PRON	_	Case=Gen|Number=Plur|Person=1|PronType=Prs	1	mod:poss/m	_	Gloss==1Plur.Gen
3-4	ʧímtə	_	_	_	_	_	_	_	_
3	ʧím	ʧím	ADP	_	_	0	root	_	Gloss=with
4	-tə	-tə	PRON	_	Case=Acc|Number=Sing|Person=3|PronType=Prs	3	comp/m	_	Gloss==3Sing.Acc|wordform==tə|highlight_dep=red
5	máː	máː	PART	_	PartType=Top	3	discourse@top	_	Gloss=even
6	//	//	PUNCT	_	_	3	punct	_	Gloss=PUNCT
</conll>

