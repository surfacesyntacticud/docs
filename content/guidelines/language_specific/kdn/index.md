---
title: "Chikunda"
type: doc
status: "DRAFT: to be revised"
---

# Chikunda (kdn)

## General information

Chikunda (ISO 639-3 `kdn`, Bantu N42) is spoken along the Zambezi and the Luangwa, where Zimbabwe, Mozambique and Zambia
meet.

## Treebank information

A SUD treebank of the glossed texts of the OriKunda corpus (ANR OriKunda, Rozenn Guérois, LLACAN (CNRS)) is in
preparation by Rozenn Guérois, Kim Gerdes and Sylvain Kahane: six monologues and conversations, 398 utterances,
2,685 words, aligned with the audio. It is not released yet.

## Annotation choices

- Tokens are the words of the transcription. Subject and object agreement prefixes stay inside the verb; a lexical
  subject is therefore optional, and a fronted object resumed by an object prefix is `dislocated`.
- Nouns carry their class: `NounClass=Bantu1` … `Bantu18`. The morph segmentation and glosses of the OriKunda team are
  kept in MISC (`MSeg`, `MGloss`).
- The copula (*ni*, *ndi-*) is an AUX that heads its predicate (`comp:pred`); adpositions and connectives (*wa*, *ya*,
  *na*) head their complement (`comp`).
- A free relative is headed by its verb, which carries `ClauseType=Rel` and `ExtPos=NOUN`.
- Reduplication is chained: `conj:redup` for verbs, `compound:redup` for ideophones, nouns and adverbs.

## Specific constructions

- [Locative inversion and locative arguments](./construction/locative_inversion): `subj@loc`, `comp:obj@loc`,
  `comp:obj@agent`.
- [Question and answer](./construction/question_answer): `parataxis:qa`.
