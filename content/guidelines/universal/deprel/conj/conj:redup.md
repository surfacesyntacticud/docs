---
title: conj:redup
request: pattern { X -[1=conj, 2=redup]-> Y }
scope:
  schema: SUD
type: doc
tags:
 - spoken
 - deprel
---

The `conj:redup` relation encodes syntactic reduplication.

<conll>
# lang = Gbaya
# sent_id = GYA_PRD_NARR_01_T16-C6_059-059
# text = bêm H-gasi nɛ́nɛ́ H-gasi nɛ́nɛ́
# text_phonetic = bêm gásí nɛ́nɛ́ gásí nɛ́nɛ́
# text_en = The child is growing up, the child is growing up
1	bêm	bêm	NOUN	N	_	2	subj	_	Gloss=enfant|MGloss=enfant|MSeg=bêm|nWord=1|RX=N
2	H-gasi	gasi	VERB	V	_	0	root	_	Gloss=grandir|MGloss=INAC-grandir|MSeg=H-gasi|nWord=2|RX=V
3	nɛ́nɛ́	nɛ́nɛ́	PART	MV	_	2	mod	_	Gloss=en_allant|MGloss=en_allant|MSeg=nɛ́nɛ́|nWord=3|RX=MV
4	H-gasi	gasi	VERB	V	_	2	conj:redup	_	Gloss=grandir|MGloss=INAC-grandir|MSeg=H-gasi|nWord=4|RX=V|highlight_dep=red
5	nɛ́nɛ́	nɛ́nɛ́	PART	MV	_	4	mod	_	Gloss=en_allant|MGloss=en_allant|MSeg=nɛ́nɛ́|nWord=5|RX=MV
</conll>
