---
title: "Question and answer"
request: |
  pattern { Q -[parataxis:qa]-> A }
scope:
  schema: SUD
  lang: kdn
type: doc
status: "DRAFT: to be revised"
---

# Question and answer: `parataxis:qa`

In Chikunda narratives, a speaker often asks a question and answers it at once, within the same utterance. The answer
is juxtaposed to the question: it is a [`parataxis`](../../../universal/deprel/parataxis/index), with the subtype `qa`, and the
question is its governor (the relation goes from left to right). `parataxis:qa` is used 14 times in the treebank.
The subtype is not used in other SUD treebanks; it converts to UD `parataxis`.

## A question and its answer

The speaker asks herself "what did I do?" (*tani* "how, what") and answers "I saw it":

<conll>
# sent_id = kdn.zim.ka_mon03_025
# text = ŋombe zangu nɗaziita tani nɗaziona
# text_en = my cattle, what did I do? I saw it.
1	ŋombe	ŋombe	NOUN	_	NounClass=Bantu9	3	dislocated	_	Gloss=NC9/10-cow
2	zangu	angu	DET	_	Poss=Yes|PronType=Prs	1	det	_	Gloss=PP10-POSS.1SG
3	nɗaziita	it	VERB	_	_	0	root	_	Gloss=SP1SG\V-PFV-OP10-do, make-FV
4	tani	tani	ADV	_	PronType=Int	3	mod	_	Gloss=how
5	nɗaziona	on	VERB	_	_	3	parataxis:qa	_	Gloss=SP1SG\V-PFV-OP10-see-FV|highlight_dep=red
</conll>

## A constituent completed after a question

The speaker starts a constituent, asks "what?" in its place, and then gives it: *kuti ziite tani* "so that they do
what?", then *ziwoneke* "(so that) they are found". The completed form is the answer, `parataxis:qa` of the question:

<conll>
# sent_id = kdn.zim.ka_mon03_016
# text = ati ah zhayi ŋombezi zakhaɾa paɗuzi kuti ziite tani ziwoneke
# text_en = they said "ah, right now, the cattle is near to be what? to be found.
1	ati	ti	VERB	_	_	0	root	_	Gloss=SP2-say
2	ah	ah	INTJ	_	_	5	discourse	_	Gloss=ah
3	zhayi	zhayi	ADV	_	_	5	mod	_	Gloss=really
4	ŋombezi	ŋombe	NOUN	_	NounClass=Bantu9	5	subj	_	Gloss=NC9/10-cow=DEM.10
5	zakhaɾa	khaɾ	VERB	_	_	1	comp:obj	_	Gloss=SP10-PRF-be, stay-FV
6	paɗuzi	paɗuzi	ADV	_	_	5	mod	_	Gloss=near
7	kuti	kuti	SCONJ	_	_	5	mod	_	Gloss=that
8	ziite	it	VERB	_	_	7	comp	_	Gloss=SP10-do, make-SBJV
9	tani	tani	ADV	_	PronType=Int	8	mod	_	Gloss=how
10	ziwoneke	on	VERB	_	_	8	parataxis:qa	_	Gloss=SP10-see-NTR-SBJV|highlight_dep=red
</conll>

The same pattern occurs with a truncated word said as a question and repeated in full (*kuenda kamusa… kamusambika* "to go and
what? to go and be cleaned", kdn.moz.zb_mon02_003): the truncated word keeps the syntactic position, and the full word is
`parataxis:qa` of it.

## Not `parataxis:qa`

A question tag (*na*, *nandi* "right?") is not a question: it is `discourse:tag`.

Examples: Chikunda SUD treebank in preparation (OriKunda corpus, Rozenn Guérois); `Gloss` is the morph gloss of the OriKunda team.
