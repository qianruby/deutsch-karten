# Deutsch Karten

A single-file German vocabulary learning tool built for personal use while studying German at B1 level.

## Features

- Word cards with grammatical gender (der/die/das), syllable breakdown, and morpheme analysis
- Colour-coded syntax annotation for example sentences (nouns, verbs, prepositions, adjectives, adverbs, conjunctions)
- Grouping of related tokens (article + noun, modal + infinitive, preposition + relative pronoun)
- Incomplete card filter to track words still missing example sentences
- Duplicate detection: same word + same meaning merges; same word + different meaning creates a new card
- All data stored in browser localStorage — no server, no account

## Usage

Download `deutsch_karten.html` and open it directly in your browser. No installation or dependencies required.

## Design note

Several AI features were considered during development (automatic syllable splitting, morpheme analysis, grammar correction on example sentences) and deliberately left out to keep the tool lightweight and fully under user control.
