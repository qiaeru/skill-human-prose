# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2026-12-28

### Added

- A rule against flattening: when a cliché carries the author's thesis, joke, or opinion, the edit keeps what it carries, and a cut closer is not replaced by another moral.
- The note on an edited text can name a fact the reader needs in order to act and the text leaves out, such as the time of an outage.
- Documentation gets reordered and put in direct address when it is stiff, and a draft carries the courtesies its genre expects, such as a brief apology when the writer is at fault.
- A technical term used in its technical sense is left alone.
- French: a comma alone no longer joins two independent clauses.

### Changed

- The skill is rewritten for recent models, which drop most AI clichés unprompted. It now targets what they get wrong while editing: adding, flattening, and overcorrecting. An English edit loads about 12,000 characters instead of 29,000, or up to 100,000 when it opened the catalogs.
- An edit comes back with a note of two or three plain sentences, with no count of failing checks.
- French asks for a link between sentences where the source holds one, no longer for subordination as a rule, and keeps documentation in plain sentences.
- Evals: the graders follow the new note, judge a locale file on its values alone, and accept a "donc" as a link in French.

### Removed

- The catalogs of phrases and structures and the before-and-after example files, in both languages. The rules files keep the tells that still matter and three examples each.
- Validator: the check on numbered rules and examples, which no longer exist.

## [1.5.1] - 2026-12-08

### Fixed

- Example rewrites in both languages that stretched their source now keep to it: a promise stated as a fact, a property or an order of steps the source never gave, a question turned into a choice between two.

## [1.5.0] - 2026-12-02

### Added

- New tells in both languages: "the part" standing in for the thing ("The hard part is X"), a subject held back for a reveal ("There's one thing slowing releases: manual QA."), an infomercial tease ("But that's not all"), a concession that names no exception ("While every team is different"), a debate the text never shows ("has shaped discussions about X, Y, and Z"), a preamble that calls the subject minor before claiming it matters, and a record staged as proof ("his website identifies him as").
- A text typed fast for its own channel (a chat message, a rant, a review) keeps its lowercase and fragments, needs more than one tell before an edit, and keeps its anger.
- Closing tags and notes addressed to "the AI" or signed by an operator inside the text are treated as text to correct.
- File mode reads the file from disk before editing, even one written earlier in the session.

### Changed

- The core rules of each language now state their principle in one line, and their counterweights live once, in the quick checks. The French rules file loads about 450 fewer words on every trigger.
- The English vocabulary tables drop the words recent models no longer overuse and the redundant rows; a word missing from them gets the same test instead of a longer list.
- A clean text comes back with a short note: no optional suggestion of taste, and no account of which references were opened.

## [1.4.0] - 2026-11-08

### Added

- A reversed contrast ("Rather than adding a new tool, it connects the old ones.") and a corrective disclaimer the source never gave, in both languages.
- Fidelity checks also cover the order of events and a link grown into a cause ("linked to" turned into "caused by").
- A check for paragraphs held to one sentence length with nothing but periods and commas.
- Catalog entries for fronted clauses at the head of sentence after sentence, a second hook, a comparison the text can't back, empty social proof, headings that name a part of the document, one-sentence-per-line posts, and two stock metaphors. English also lists words recent models lean on, in the density tier.
- Evals: an Indian English email and a Quebec French email keep their idioms and vocabulary.

### Changed

- An audit marks a lone em dash low priority, since it proves little alone; a rewrite still removes it.
- English drops the "12 to 25 words" target, so sentence length follows the idea.
- A text in another variety keeps its idioms, with Indian English named; French now protects Quebec, Belgian, and Swiss usage.
- Plain habits ("there is," "in order to," a lone "very") and a second-language writer's stiff phrasing aren't tells.
- A request to get past a detector also gets no broken punctuation.
- Evals: the French locale case lets the welcome exclamation stay, which its judges read inconsistently.

## [1.3.1] - 2026-10-23

### Changed

- The plugin and marketplace descriptions are a short summary without trigger phrases, in the shape the owner's other plugins share; the skill description keeps the triggers.

## [1.3.0] - 2026-10-22

### Added

- A reframe with no "not" ("Most teams think X. They have Y.", « À première vue X. En réalité, Y. ») counts as the false contrast, with an example in each language.
- Fidelity checks: a rewrite keeps the source's certainty, negation, and conditions, invents no experience or opinion for the writer, and doesn't brighten bad news, again with an example in each language.
- Truth and moral adjectives laid on things ("an honest estimate") and a closing question that only fishes for a reaction.
- A request to get past an AI detector gets the same edit, with no noise added to fool it.
- Evals: a French code file whose comments keep plain spaces while its displayed strings take non-breaking ones.

### Changed

- The delivery note describes the delivered text, never a change it doesn't show.
- In a casual first-person text, a question that carries the writer's humor ("You know that moment when...? Yeah, me too.") stays; the rule still catches a question that stands in for a claim.
- English: "not only X but also Y" keeps X when X is true ("X and Y"), as the French rule already did.
- Evals: the quick-test graders follow the rules on length and on a named audience, and the English one splits its criteria in three.

### Fixed

- French: no more non-breaking spaces in code files. Comments, file header descriptions, docstrings, and log messages keep plain spaces, and only strings shown to the end user (interface labels, page text, locale values) take them.

## [1.2.0] - 2026-10-21

### Added

- A reply that re-explains what its reader already knows (their own problem, the diagnosis, the proof) before reaching the decision, with an example in each language.
- Text that describes itself now covers how it was compiled or checked and a layout the reader can already see, not only what it replaced.
- The spaced en dash and the double hyphen that stand in for a banned em dash count as the em dash; French treats the incise dash the same whatever its width, and a range keeps its en dash.
- A heading written for effect, and a sentence that names what the example before it showed.
- Validator: spaced en dashes and double hyphens in prose.
- Evals: a reply in a review thread.

### Changed

- English: a compound the dictionary always hyphenates ("third-party") keeps its hyphen after the noun.
- French: core rules 21 to 24 (assistant register, the objection nobody raised, staging, inflated significance) are gone, since the quick checks already carried them; their quoted cues and exceptions moved into the checks, and rule 25 became rule 21.

## [1.1.0] - 2026-09-23

### Added

- A process for drafting a text from scratch, with its own delivery: the text alone, no count and no list of changes.
- Invoking the skill by name opens the reference catalogs before correcting.
- When a writing sample uses a single-instance tell (an em dash, say), the note names the conflict so the author can overrule it.
- A fidelity check on scope and ranking words ("only," "first," "most"; « seul », « la plupart ») lost while reshaping a sentence.
- A test for objections nobody raised: cut the sentence that answers an earlier draft rather than informing the reader.
- English: stacked hyphenated compounds on one noun.
- French: "performant" and "innovant" join the empty adjectives.
- Validator: numbered references to rules and examples must exist, and SKILL.md and the rules files stay under a size budget.
- Evals: drafting in both languages, a writing sample that conflicts with a rule, and an unsupported language.

### Changed

- English now counts the not-X-but-Y contrast, the staged line, the objection nobody raised, and meta-commentary on a single instance, as French already did.
- Delivery notes follow the rules they report on: a few plain sentences, no bold labels, set apart from the corrected text.
- A gap the text admits is handled the same way in both languages: cut the guess, cut the admission unless the reader needs it, flag the gap to the author.
- British, Canadian, and Australian English keep their own spelling and punctuation.
- French: the table for repeated words offers only precise words, no longer synonyms that rotate a referent's name or reintroduce tells.
- Interface files: the micro-label checks now include intensifiers and typographic crutches in English, and "-ment" adverbs, empty adjectives, and hollow verbs in French.

### Fixed

- French examples 14, 20, and 32 added a word or a fact their "Before" lacked.

## [1.0.0] - 2026-09-22

- Initial release.

[Unreleased]: https://github.com/qiaeru/skill-human-prose/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/qiaeru/skill-human-prose/compare/v1.5.1...v2.0.0
[1.5.1]: https://github.com/qiaeru/skill-human-prose/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/qiaeru/skill-human-prose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/qiaeru/skill-human-prose/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/qiaeru/skill-human-prose/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/qiaeru/skill-human-prose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/qiaeru/skill-human-prose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/qiaeru/skill-human-prose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/qiaeru/skill-human-prose/releases/tag/v1.0.0
