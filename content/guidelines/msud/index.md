---
title: mSUD Guidelines
---


In the **SUD**  framework, it is possible to annotate the data at the morpheme level.

> [!note] Related publication
> You can find a more detailed motivation and explanation in the publication:
>
> Bruno Guillaume, Kim Gerdes, Kirian Guiller, Sylvain Kahane, and Yixuan Li. 2024. [Joint Annotation of Morphology and Syntax in Dependency Treebanks](https://aclanthology.org/2024.lrec-main.836/). In Proceedings of the 2024 Joint International Conference on Computational Linguistics, Language Resources and Evaluation (LREC-COLING 2024), pages 9568–9577, Torino, Italia. ELRA and ICCL.

**mSUD**  proposed to annotate data at the morph-level.
It was introduced for low-resources languages without a written tradition.
For these languages, deciding where are the syntactic words which are expected by the UD convention is not straighforward.
Often IGT description are at the morph level and it is easier to start a treebank using mSUD rather than SUD.
In the mSUD treebanks, syntactic words boundaries may be encoded in two different ways:
 - With specific dependency relations (with suffix `/m`). A dependency relation with such a relation is consider to be internal to the syntactic word.
 - With the traditional notation with the dash symbol for prefixes (*pref-*) or suffixes (*-suff*).

These syntactic words boundaries indications are used to produce the SUD versions of the treebanks.

| mSUD treebank | `/m` dependencies | *dash* affixes |
|----------|:-----:|:-----:|
| mSUD_Beja-Autogramm |        ✅        |        ✅        |
| mSUD_Bokota-ChibErgIS |        ✅       |        ✅        |
| mSUD_Chinese-Beginner |         ✅      |       ❌         |
| mSUD_Chinese-PatentChar |        ✅       |       ❌         |
| mSUD_Ika-ChibErgIS |      ✅         |        ✅        |
| mSUD_Nenets-Tundra |       ❌       |       ✅         |
| mSUD_Northwest_Gbaya-Autogramm |       ❌       |        ✅        |
| mSUD_Pesh-ChibErgIS |      ✅         |        ✅        |



**mSUD** can also be used to describe syntax in language for which the word boundaries are more difficult to established, like Chinese of Japanese.
It is used in two Chinese treebanks ([mSUD_Chinese-Beginner](https://github.com/surfacesyntacticud/mSUD_Chinese-Beginner) and [mSUD_Chinese-PatentChar](https://github.com/surfacesyntacticud/mSUD_Chinese-PatentChar)). In these two treebanks, text is tokenized at the character level.

Here is a **mSUD**  annotation in Beja:

<conll>
# lang = Beja
# sent_id = BEJ_MV_NARR_14_sijadok_360-360
# text = islaːm =oː i- si- ʃboːbi /
# text_en = He becomes a good Muslim.
1	islaːm	_	NOUN	N	Gender=Masc	4	comp:obj	_	Gloss=Islam|RX=[N].[M]|TokenType=Root
2	=oː	_	PRON	PRO	Case=Acc|Number=Sing|Person=3|Poss=Yes	1	udep@poss	_	Gloss==POSS.3SG.ACC|RX==[PRO]|TokenType=Clit
3	i-	_	PRON	PNG	Gender=Masc|Number=Sing|Person=3	4	subj/m	_	Gloss=3SG.M-|RX=[PNG]-|TokenType=InflAff|highlight_dep=red|highlight=red
4	si-	_	AUX	V1	VerbClass=1|Voice=Cau	0	root	_	DerPos=VERB|Gloss=CAUS-|RX=[V1].[DER]-|TokenType=DerAff|highlight=red
5	ʃboːbi	_	VERB	V1	Aspect=Imp|VerbClass=1	4	comp/m	_	Gloss=be_good\IPFV|RX=[V1].[IRG]|TokenType=Root|highlight_dep=red
6	/	_	PUNCT	PUNCT	_	4	punct	_	Gloss=PUNCT|RX=[PUNCT]|TokenType=Break
</conll>

and the corresponding SUD annotation: 

<conll>
# lang = Beja
# sent_id = BEJ_MV_NARR_14_sijadok_360-360
# text = islaːm =oː isiʃboːbi /
# sound_url = https://corporan.huma-num.fr/Archives/media/BEJ/WAV/BEJ_MV_NARR_14_SIJADOK.WAV
# phonetic_text = islaːmoː isiʃboːbi /
# text_en = He becomes a good Muslim.
1	islaːm	_	NOUN	N	Gender=Masc	3	comp:obj	_	Gloss=Islam|RX=[N].[M]|TokenType=Root
2	=oː	_	PRON	PRO	Case=Acc|Number=Sing|Person=3|Poss=Yes	1	udep@poss	_	Gloss=POSS|RX==[PRO]|TokenType=Clit
3	isiʃboːbi	_	VERB	V1	Aspect=Imp|Gender=Masc|Number=Sing|VerbClass=1	0	root	_	Gloss=CAUS.be_good|MGloss=3SG.M-CAUS-be_good\IPFV|MSeg=i-si-ʃboːbi|RX=[PNG]-[V1].[DER]-[V1].[IRG]|TokenType=Root
4	/	_	PUNCT	PUNCT	_	3	punct	_	Gloss=PUNCT|RX=[PUNCT]|TokenType=Break
</conll>
