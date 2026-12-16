# Changelog

## v1.1.0 (2026-12-16)

Annotation fixes. Errors in the human annotation and two artifacts of the digitized texts are fixed before enrichment, and the corpus is enriched again. `preprocessing/annotation_fixes.ipynb` applies the fixes to the Label Studio export (`input/entire_corpus.json`, which is kept as it is), writes the fixed export to `input/entire_corpus_v110.json` and runs the extender on it.

- Removed the page markers of the digitized PDF files (e.g. `PDF 9`) from the end of 16 essays, together with the 16 `DİJ` annotations that deleted them.
- Replaced the modifier letter double prime (`ʺ`, U+02BA) that 133 essays use as a quotation mark with the quotation mark (`"`), 482 characters in all. UDPipe reads `ʺ` as a letter and joins it to the word next to it, and the extender does not count it as a punctuation mark. One character replaces another, so no span moves.
- Removed 7 annotations: a `NO` annotation that adds a second opening quotation mark inside a quotation the learner already opened, a `NO` annotation that lies inside another one making the same fix and changes nothing itself, and 5 annotations whose correction is the text of their span and whose intended correction is unclear.
- Fixed 54 spans: widened 5 that were shorter than the text their correction replaces (one stopped before the last word of its sentence, which its correction rewrites), 1 so that the opening quotation mark added to its correction stands next to the quoted word and 2 that left out the first letter of the word they correct, and narrowed 17 that covered a quotation mark of the learner which their correction dropped and 29 that covered the learner's sentence-final period which their correction dropped, so that the sentence ran into the next one.
- Fixed 171 corrections (`corrText`) that did not say what the annotator meant: a typo (43), a repeated word (36), a correction that changed nothing (23), a correction that lost the correction of an annotation inside it (14), a lost space (12), a missing capital after a period that the correction adds (9), a missing quotation mark (8), a correction that lost the punctuation mark of an annotation inside it (7), a stray character (4), a stray period (4), a garbled correction (3), a nonstandard spelling (3), a lost quotation mark (2), a stray capital after a period that the correction removes (2) and a repeated piece of a word (1). `preprocessing/correction_fixes.csv` lists each fix with the old and the new correction and the reason.
- Added 99 `BH` (capitalization) annotations where a correction changes a sentence boundary but the case of the next word does not follow: 89 where a correction ends a sentence and the next word stays lowercase, and 10 where a correction joins two sentences and the next word keeps its capital. Their ids, `v110BH0001` to `v110BH0099`, have the length and the alphabet of the Label Studio ids. `preprocessing/added_annotations.csv` lists each with its span, its correction, the reason and the annotation that changes the boundary.
- Repaired 442 punctuation artifacts that corrections left in 181 essays: a doubled mark, two conflicting marks, a space before a mark or a second mark after a quotation. The correction drops its copy of the mark or its trailing space, the span is widened over the learner's mark or space that the correction replaces, or a deletion next to the artifact takes that mark or space. The repairs change 131 spans and 304 corrections.
- Set 516 erroneous strings (`incorrText`) to the text their span delimits: 41 ended with a space outside the span, 1 lacked the span's leading space, 3 held an error type code instead of the text, 179 belong to the fixed and repaired spans, and 292 held the replaced `ʺ`.
- Added the notebook (`preprocessing/annotation_fixes.ipynb`), its list of correction fixes (`preprocessing/correction_fixes.csv`), its list of added annotations (`preprocessing/added_annotations.csv`) and the fixed export (`input/entire_corpus_v110.json`), which `input/readme.md` now describes.

Effect on the corpus:

- 32,278 error instances (32,202 in v1.0.2, 23 annotations removed and 99 added). Every correction changes the text of its essay.
- The 302 essays that no fix touches are identical to v1.0.2, facets included. In the other 370, 360 error instances have new facets: 298 fixed ones and 62 whose context changed. In 104 of them only the phenomenon changed, mostly for punctuation errors whose quotation marks the extender now counts. 23 error instances gained morphological facets they lacked, and 7 lost theirs: 3 now nested in a widened span (2 in essay 318, 1 in essay 691), where the extender does not find their corrected words in the outer correction; 2 whose correction became a deletion (essays 681 and 695); and 2 whose corrected word stands right next to a quotation mark (essays 340 and 377), where the extender does not find it, as already happens next to the curly quotation marks (`“`, `”`) in v1.0.2.
- The 99 added `BH` annotations have the facets of a capitalization error: level Orthography, phenomenon Misuse, unit Sentence (89, a word that begins a sentence) or Word (10), and the part of speech and lexical features of the word.
- The metadata and the extender (`src/`) are unchanged.
- `output/results_entire_corpus.json` holds the same records as `output/results_entire_corpus_with_reconstructed_tasks.json`, in the same order, without the reconstructed texts.
- SHA-256 of the corpus files:
  - `output/results_entire_corpus.json`: `285b12c5516faced8d7f9e2b5f88c6ea729b51b181d7c227d3be2ae5fe7a1918`
  - `output/results_entire_corpus_with_reconstructed_tasks.json`: `1166604c0e8b1710491518370731f2544d498d5c4df334f17d8c7acc6b6f85e9`

## v1.0.3 (2026-12-14)

License update. The license now matches the one stated in the paper that describes the corpus: the source code is under the MIT License (`LICENSE`), and the corpus and all other data and documents are under CC BY 4.0 (`LICENSE-DATA`); `README.md` says so. Versions up to v1.0.2 were released under GPL-3.0.

- No change to the corpus or to the behavior of the extender. The corpus files are those of v1.0.2.
- Removed `Levenshtein` and `python-Levenshtein` from `requirements.txt`. No file has used them since the extender switched to UDPipe.

## v1.0.2 (2026-11-24)

Archive fix. The Zenodo archive of v1.0.1 holds Git LFS pointer files instead of the two corpus files in `output/`. This version has the same data as v1.0.1, and its archive includes both files.

- No change to the corpus or to the behavior of the extender.
- Added `RevisionOfTags.pdf` and `Annotation_Extender_Technical_Details.pdf`, and shortened a comment in `src/main.py`.
- SHA-256 of the corpus files, unchanged since v1.0.1:
  - `output/results_entire_corpus.json`: `f63c9021ba08e9a8a33cba262b76df287b74ba0fed5ce8ee103d04068199ce74`
  - `output/results_entire_corpus_with_reconstructed_tasks.json`: `e80749fd0be3fb168a24826b9e84d75d342728b39a42a63c1ca7fc272d301088`

## v1.0.1 (2026-04-09)

Writer metadata fix.

- Corrected `nationality` from `male` to `albania` in the 23 error instances of one essay, in both corpus files and in `input/_metadata.xlsx`.
- Added `output/results_entire_corpus_with_reconstructed_tasks.json`, which adds the reconstructed (corrected) text of the essay to every error instance.
- Both corpus files are stored with Git LFS from this version on. The Zenodo archive of this version therefore holds LFS pointer files instead of the corpus files; the same data is in the archive of v1.0.2.

## v1.0.0 (2026-01-30)

First stable version: the annotation extender and the taxonomically enriched corpus (`output/results_entire_corpus.json`, 32,202 error instances).
