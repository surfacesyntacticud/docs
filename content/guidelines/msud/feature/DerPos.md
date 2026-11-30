---
title: DerPos
request: pattern { X [DerPos] }
scope:
  schema: mSUD
type: doc
tags:
  - feature
---


# POS for derivation

Derivational affix bears a `DerPos` feature indicating the upos of the stem resulting form the derivation.
This feature characterizes the affix and is different from the `ExtPos` (for external POS) feature already used in some UD or SUD treebanks to indicate the POS of a unit
when it is different from what can be expected from its parts.

In the example below, a nominalizer paired with a verb root is labeled as SCONJ,
since a verb combined with a subordinating conjunction exhibits noun phrase-like behavior.

<conll>
# lang = Beja
# sent_id = BEJ_MV_NARR_12_witch_050-051
# text = jandiːn -anaː =t jhak -ta =ajt /
# text_en = Because Tattletale started...
1	jandiːn	_	VERB	V2	VerbClass=2	2	comp/m	_	Gloss=report|RX=[V2]|TokenType=Root
2	-anaː	_	SCONJ	N.V	_	4	subj	_	DerPos=NOUN|Gloss=-N.AGN|RX=-[N].[V]|TokenType=DerAff|highlight=red
3	=t	_	DET	DET	Gender=Fem	2	det	_	Gloss==INDF.F|RX==[DET]|TokenType=Clit
4	jhak	_	VERB	V2	VerbClass=2	6	comp	_	Gloss=get_up|RX=[V2]|TokenType=Root
5	-ta	_	PRON	TAM.PNG	Aspect=Perf|Gender=Fem|Number=Sing|Person=3	4	subj/m	_	Gloss=-PFV.3SG.F|RX=-[TAM].[PNG]|TokenType=InflAff
6	=ajt	_	SCONJ	CONJ	_	0	root	_	Gloss==CSL|RX==[CONJ]|TokenType=Clit
7	/	_	PUNCT	PUNCT	_	6	punct	_	Gloss=PUNCT|RX=[PUNCT]|TokenType=Break
</conll>

Of course, the `DerPos` value is used in the conversion to SUD to compute the `upos` of the syntactic word:

<conll>
# sent_id = BEJ_MV_NARR_12_witch_050-051
# text = jandiːnanaː =t jhakta =ajt /
# sound_url = https://corporan.huma-num.fr/Archives/media/BEJ/WAV/BEJ_MV_NARR_12_WITCH.WAV
# phonetic_text = jandiːnaːnaːt jhaktaːjt /
# text_en = Because Tattletale started...
1	jandiːnanaː	_	NOUN	V2	VerbClass=2	3	subj	_	Gloss=report.N.AGN|MGloss=report-N.AGN|MSeg=jandiːn-anaː|RX=[V2]-[N].[V]|TokenType=Root|highlight=red
2	=t	_	DET	DET	Gender=Fem	1	det	_	Gloss=INDF|RX==[DET]|TokenType=Clit
3	jhakta	_	VERB	V2	Gender=Fem|Number=Sing|VerbClass=2	4	comp	_	Gloss=get_up|MGloss=get_up-PFV.3SG.F|MSeg=jhak-ta|RX=[V2]-[TAM].[PNG]|TokenType=Root
4	=ajt	_	SCONJ	CONJ	_	0	root	_	Gloss=CSL|RX==[CONJ]|TokenType=Clit
5	/	_	PUNCT	PUNCT	_	4	punct	_	Gloss=PUNCT|RX=[PUNCT]|TokenType=Break
</conll>