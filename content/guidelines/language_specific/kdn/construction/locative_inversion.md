---
title: "Locative inversion"
request: |
  pattern { V -[comp:obj@agent]-> A; V -[subj@loc]-> L }
scope:
  schema: SUD
  lang: kdn
type: doc
status: "DRAFT: to be revised"
---

# Locative inversion and locative arguments

The locative classes 16 (*pa-*), 17 (*ku-*) and 18 (*mu-*) are noun classes: a noun with a locative prefix, and a
locative demonstrative (*pano* "here", *kuɾe* "there"), trigger class 16–18 agreement on the verb, on relative verbs
and on demonstratives. Following Rozenn Guérois, a locative phrase is analysed as a nominal argument, not as an
adverbial: subject when the verb agrees with it, direct object when it is an argument of the verb (decided on
2 December 2026). The same analysis is given for Chichewa, a closely related language, by Bresnan & Kanerva (1989,
*Locative inversion in Chicheŵa*, Linguistic Inquiry 20).

Both relations carry the deep feature `@loc`, so that locative subjects and objects can be found and converted
together. `@loc` is not yet in the [list of deep features](../../../universal/deprel/deep_features/index); it is used
in SUD_Ruuli-RDT, a Bantu treebank (`mod@loc`), and in SUD_Chinese-Beginner (`mod@loc`, `comp:obl@loc`); the Zaar and
Hausa treebanks have a locative [`@L`](../../../universal/deprel/deep_features/L).
The two should be harmonised.

## Locative inversion: `subj@loc` and `comp:obj@agent`

The verb agrees in class 16, 17 or 18 (subject prefix `SP16`, `SP17`, `SP18`). The locative that controls this
agreement is the subject, `subj@loc`. The logical subject follows the verb without agreeing with it: it is
`comp:obj@agent`, as in the [impersonal constructions](../../../universal/deprel/deep_features/agent) of other languages.

A locative demonstrative stays ADV with `PronType=Dem` (like *here*, *there*), also when it is the subject:

<conll>
# sent_id = kdn.zim.ka_mon03_014
# text = ati aah ko na imwe pano pambaɓweɾa ŋombe
# text_en = he said "ah, hey, please, did any cattle come here?"
1	ati	ti	VERB	_	_	0	root	_	Gloss=SP1-say
2	aah	aah	INTJ	_	_	7	discourse	_	Gloss=ah
3	ko	ko	PART	_	_	7	discourse	_	Gloss=Q
4	na	na	PART	_	_	7	discourse:tag	_	Gloss=Q_tag
5	imwe	imwe	PRON	_	PronType=Prs	7	vocative	_	Gloss=PRO.2PL
6	pano	pano	ADV	_	PronType=Dem	7	subj@loc	_	Gloss=16.DEM.II|highlight_dep=red
7	pambaɓweɾa	ɓweɾ	VERB	_	_	1	comp:obj	_	Gloss=SP16-PRF-CONT-come-FV
8	ŋombe	ŋombe	NOUN	_	NounClass=Bantu9	7	comp:obj@agent	_	Gloss=NC9/10-cow|highlight_dep=red
</conll>

A locative noun as subject (*pa-mhuka* "among the animals", class 16 over class 9/10); the verb *paɗashota* agrees in
class 16:

<conll>
# sent_id = kdn.zim.ka_mon08_016
# text = pamhuka zonse za muthengo apa paɗashota kamhuka kaɓodzi katsuɾo
# text_en = of all the animals of the forest, there was short (< Engl) of one small animal, the small hare
1	pamhuka	mhuka	NOUN	_	NounClass=Bantu9	6	subj@loc	_	Gloss=NC16-NC9/10-animal|highlight_dep=red
2	zonse	ense	DET	_	PronType=Tot	1	det	_	Gloss=PP10-all
3	za	a	ADP	_	_	1	mod	_	Gloss=PP10-CONN
4	muthengo	thengo	NOUN	_	NounClass=Bantu5	3	comp	_	Gloss=NC18-NC5-forrest
5	apa	apa	DET	_	PronType=Dem	1	det	_	Gloss=16.DEM.I
6	paɗashota	shot	VERB	_	_	0	root	_	Gloss=SP16-PFV-short\<eng-FV
7	kamhuka	mhuka	NOUN	_	NounClass=Bantu9	6	comp:obj@agent	_	Gloss=NC12-NC9/10-animal|highlight_dep=red
8	kaɓodzi	ɓodzi	NUM	_	_	7	det	_	Gloss=NP12-one.NUM
9	katsuɾo	tsuɾo	NOUN	_	NounClass=Bantu12	7	conj:appos	_	Gloss=NC12-hare
</conll>

When no locative is expressed, the verb still agrees in class 16 and the logical subject is `comp:obj@agent`, with no
`subj`:

<conll>
# sent_id = kdn.zim.ka_mon03_001
# text = ɾekani titatike ici ni cinango pomwe panifunikana dzina ɾangu ndine DC
# text_en = let us begin, this is another tale again, needed there is my name, I am DC
1	ɾekani	ɾeka	VERB	_	_	0	root	_	Gloss=leave=PLA
2	titatike	tatik	VERB	_	_	1	comp:obj	_	Gloss=SP1PL-begin-SBJV
3	ici	ici	PRON	_	PronType=Dem	4	subj	_	Gloss=7.DEM.1
4	ni	ni	AUX	_	_	1	parataxis	_	Gloss=COP
5	cinango	nango	ADJ	_	_	4	comp:pred	_	Gloss=NP7-other
6	pomwe	pomwe	ADV	_	_	4	mod	_	Gloss=again
7	panifunikana	fun	VERB	_	_	4	parataxis	_	Gloss=SP16-IPFV-want-NTR-RECP-FV
8	dzina	dzina	NOUN	_	NounClass=Bantu5	7	comp:obj@agent	_	Gloss=NC5-name|highlight_dep=red
9	ɾangu	angu	DET	_	Poss=Yes|PronType=Prs	8	det	_	Gloss=PP5-POSS.1SG
10	ndine	ndi	AUX	_	_	7	parataxis	_	Gloss=COP=PRO1SG
11	DC	DC	PROPN	_	_	10	comp:pred	_	Gloss=DC
</conll>

## Locative arguments: `comp:obj@loc`

A locative noun that is an argument of the verb (*kufika* "arrive (at)", *ikha* "put (in)", applicatives) has no
adposition: the locative prefix is a class prefix. Such an argument is a direct object, `comp:obj@loc`
(see [`comp:obj`](../../../universal/deprel/comp/comp:obj): an object that forms no construction with a preposition is direct). A locative
that is not an argument is `mod`.

<conll>
# sent_id = kdn.zim.ka_mon03_012
# text = ɓasi acienda acienda acienda mpaka aɗazafika m̩phiɾi
# text_en = keeping on traveling traveling traveling until he reached a mountain,
1	ɓasi	ɓasi	ADV	_	_	2	mod	_	Gloss=only
2	acienda	end	VERB	_	_	0	root	_	Gloss=SP1-SIM-go-FV
3	acienda	end	VERB	_	_	2	conj:redup	_	Gloss=SP1-SIM-go-FV
4	acienda	end	VERB	_	_	3	conj:redup	_	Gloss=SP1-SIM-go-FV
5	mpaka	mpaka	SCONJ	_	_	2	mod	_	Gloss=until
6	aɗazafika	fik	VERB	_	_	5	comp	_	Gloss=SP1-PFV-AM.IT-arrive-FV
7	m̩phiɾi	phiɾi	NOUN	_	NounClass=Bantu5	6	comp:obj@loc	_	Gloss=NC18-NC5-mountain|highlight_dep=red
</conll>

<conll>
# sent_id = kdn.moz.zb_mon02_004
# text = aaah akamaɾa kumucita bzombziɾe akamaɾa ambamuikha n̩nyumba
# text_en = Hmmm, when they finish doing her that, when they finish, they put her at home.
1	aaah	aaah	INTJ	_	_	6	discourse	_	Gloss=ah
2	akamaɾa	maɾ	VERB	_	_	5	reparandum	_	Gloss=SP2-SIT-finish-FV
3	kumucita	cit	VERB	_	VerbForm=Inf	2	comp:obj	_	Gloss=NC15-OP1-do-FV
4	bzombziɾe	bzombziɾe	PRON	_	PronType=Dem	3	comp:obj	_	Gloss=8.DEM.IV
5	akamaɾa	maɾ	VERB	_	_	6	mod	_	Gloss=SP2-SIT-finish-FV
6	ambamuikha	ikh	VERB	_	_	0	root	_	Gloss=SP2-CONT-OP1-put-FV
7	n̩nyumba	̩nyumba	NOUN	_	NounClass=Bantu9	6	comp:obj@loc	_	Gloss=NC18-NC9/10-house|highlight_dep=red
</conll>

## Conversion to UD

`subj@loc` becomes `nsubj` (possibly with a language-specific subtype `nsubj:loc`), `comp:obj@loc` becomes `obj`; the
UD relation of `comp:obj@agent` is still to be decided. To be checked with the converter.

Examples: Chikunda SUD treebank in preparation (OriKunda corpus, Rozenn Guérois); `Gloss` is the morph gloss of the OriKunda team.
