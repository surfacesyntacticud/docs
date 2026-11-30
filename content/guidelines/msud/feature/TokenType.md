---
title: TokenType
request: pattern { X [TokenType] }
scope:
  schema: mSUD
type: doc
tags:
  - feature
---

The feature `TokenType` is optionally used to give the type of each token.
The most frequent values are:
 - `Root`: the core segment of a word
 - `DerAff`: derivational affixe
 - `InflAff`: inflectional affixe
 - `Clit`: clitique
 - `Break`: pause in oral data

Here is a example with the five different values.

<conll>
# lang = Beja
# sent_id = BEJ_MV_NARR_11_coffee_09-10
# text = imalja iniːw /
# text_en = he gives him the second one.
1	i=	_	DET	DET	Definite=Def|Gender=Masc	3	det	_	Gloss=DEF.M=|RX=[DET]=|TokenType=Clit
2	mali	_	NUM	NUM	_	3	comp/m	_	Gloss=two|RX=[NUM]|TokenType=Root
3	-a	_	X	NUM	NumType=Ord	5	comp:obj	_	DerPos=ADJ|Gloss=-ORD|RX=-[NUM]|TokenType=DerAff
4	i-	_	PRON	PNG	Gender=Masc|Number=Sing|Person=3	5	subj/m	_	Gloss=3SG.M-|RX=[PNG]-|TokenType=InflAff
5	niːw	_	VERB	V1	Aspect=Imp|VerbClass=1	0	root	_	Gloss=give\IPFV|RX=[V1].[IRG]|TokenType=Root
6	/	_	PUNCT	_	_	5	punct	_	Gloss=/|TokenType=Break
</conll>