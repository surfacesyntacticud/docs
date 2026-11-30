---
title: "mSUD deprels"
request: pattern { X -[type=m]-> Y }
scope:
  schema: mSUD
type: doc
tags:
 - deprel
---

Various relations can be used at the morpheme level.
Prototypical ones are [`comp:aux/m`](./comp:aux_m), [`comp/m`](./comp_m) and [`subj/m`](./subj_m).

Examples of other relations can be observed: see [here](https://universal.grew.fr/?custom=6b1b086db69df).

> [!Note]
> It is even possible to have only `/m` without explicitly annotating the relation.
> These relatios are removed during the conversion to SUD. See Example above (mSUD and SUD conversion).

<conll>
# lang = Chinese
# schema = mSUD
# text = 今天累死了。
# structure_verbose = Negative adjectives with "-si le"
# text_en = Today was so exhausting!
# translit = Jīntiān lèi  sǐ le!
1	今	今	NOUN	_	_	3	comp:obl@temp	_	SpaceAfter=No|Tone=1|Translit=jīn
2	天	天	NOUN	_	_	1	/m	_	Gloss=day|SpaceAfter=No|Tone=1|Translit=tiān|highlight_dep=red
3	累	累	ADJ	_	_	0	root	_	SpaceAfter=No|Tone=4|Translit=lèi
4	死	死	ADV	_	_	3	mod	_	SpaceAfter=No|Tone=3|Translit=sǐ
5	了	了	PART	_	_	3	discourse	_	Gloss=PRF|SpaceAfter=No|Tone=5|Translit=le
6	。	。	PUNCT	_	_	3	punct	_	SpaceAfter=No|Translit=。
</conll>

<conll>
# lang = Chinese
# schema = SUD
# text = 今天累死了。
# structure_verbose = Negative adjectives with "-si le"
# text_en = Today was so exhausting!
# translit = Jīntiān lèi  sǐ le!
1	今天	今天	NOUN	_	_	2	comp:obl@temp	_	SpaceAfter=No|Tone=1_1|Translit=jīn_tiān
2	累	累	ADJ	_	_	0	root	_	SpaceAfter=No|Tone=4|Translit=lèi
3	死	死	ADV	_	_	2	mod	_	SpaceAfter=No|Tone=3|Translit=sǐ
4	了	了	PART	_	_	2	discourse	_	Gloss=PRF|SpaceAfter=No|Tone=5|Translit=le
5	。	。	PUNCT	_	_	2	punct	_	SpaceAfter=No|Translit=。
</conll>