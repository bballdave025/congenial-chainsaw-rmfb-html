# congenial-chainsaw-rmfb-html
Classification ontology and illustrated annotation guides for RMMFB, maintained as Microsoft Word documents with PDF exports, an XML classifier configuration, and concise Markdown references.

<br/>

<hr/>

# RMMFB Component Links

- [manuscript-waste-reuse-finder](https://github.com/bballdave025/manuscript-waste-reuse-finder) — the 2024 conference presentation and initial experiment.
- [Family History Technology Workshop](https://fhtw.byu.edu/) — conference context.
- [Academia.edu paper](https://www.academia.edu/120229768/Manuscript_Fragments_Reused_in_Bindings_as_Untapped_Genealogical_Sources_Opportunities_for_Family_History_and_Manuscript_Studies_to_Easily_Provide_Information_for_One_Another_All_with_the_Help_of_Machine_Learning) — the paper with coauthor Keith Prisbrey based on the early work.
- [congenial-chainsaw-rmfb-html](https://github.com/bballdave025/congenial-chainsaw-rmfb-html) — the finer-grained reuse ontology.
- [dwb-ip-notes](https://github.com/bballdave025/dwb-ip-notes) — project and IP vision notes.
- [fhtw-paper-code-prep](https://github.com/bballdave025/fhtw-paper-code-prep) — paper and code preparation; check the repository before dating the project history to 2016.
- [rib-wrist-in-bin-din](https://github.com/bballdave025/rib-wrist-in-bin-din/tree/main) — broader project vision and model planning.
  - [Baseline-planning notebook](https://github.com/bballdave025/rib-wrist-in-bin-din/blob/main/Paper_Code_Prep_01.ipynb)
  - [Technical-paper draft](https://docs.google.com/document/d/1JAIL4PFmIm3_gScfscTj88yXKjorG7NIcXnTlT2IcSI/edit?usp=sharing)
- [rmmfb-private](https://github.com/bballdave025/rmmfb-private) — private owner/developer workspace for rights, split, and experiment records.

<hr/>

<br/>

## Current guide format and annotation convention

`classifier.param` is the maintained source for class settings and definitions.
Additional non-conflicting explanations from the legacy HTML have been merged
into its descriptions, together with accepted later clarifications. Explicit
author decisions govern conflicts; the shorter guides are synchronized aids.
See the [description consolidation and source mapping](docs/ONTOLOGY_DESCRIPTION_CONSOLIDATION_2026-11-17.md)
and the [exact legacy HTML backup](docs/historical/classifier.param_legacy_2026-11-17.html).

The maintained instructional workflow is **Microsoft Word source to PDF**.
The HTML presentation was abandoned because its implementation and upkeep
exceeded the needs of these classification guides. The Word/PDF workflow
was quicker to maintain and kept the instructions focused on the basics.
`classifier.param.html` and the HTML development example under
`code_screenshots_and_text_snippets` remain as historical artifacts.

### Binding context and a shared original writing surface

For the current RMMFB MVP experiments and publication, classify visible
reuse by its binding context and how the information is exposed.
Regions of one original writing surface can receive different reuse
classes when seen as an outer cover, an exposed underside, or spine
protection. Several applicable classes do not imply several original
leaves or fragments.

A turned-over cover corner can expose UCR without a tear. Earlier
information visible through an exterior cover is ORC; the analogous
visibility through front/back matter is FMR within that class's scope.
ORC still applies in the exterior view when the opposite side is functionally
FMR. Translucence alone does not create UCR. Where a slit, tear, or fold
exposes information on material identified as FMR, UCR and FMR may share
the visible region; prefer UCR if only one regional label is available.
Apply SPR to the spine-protection context. These are annotation
conventions; any expected improvement in learning or generalization is
a separate research hypothesis.

The [dated classification addendum](CLASSIFICATION_CONTEXT_ADDENDUM.md)
sets out the rule and examples, including the existing multiple-class
exceptions. It is intended as an appendix in the fuller illustrated guide,
`Simple_Classifications_-_1-or-2-pg_each.docx`, followed by PDF export.
The source-ID guide will retain its historical substance with an outdated-
instructions footer; the smallest printable guide needs consistency edits.
The current Word/PDF files have not yet been regenerated. Later ontology versions may revise the rule
with a recorded rationale; retain the convention used for each experiment.

### Version provenance

The November 8 addendum explains an existing procedure; it does not change
the annotation rules or reset their earlier procedural lock. The reviewed
repository baseline is commit
[`c8402b403055774d9eb7732952ad13c80d92b83f`](https://github.com/bballdave025/congenial-chainsaw-rmfb-html/tree/c8402b403055774d9eb7732952ad13c80d92b83f).
This is an explicit documentation snapshot recorded on November 8, 2026,
not a claim that this was the original freeze commit. The exact earlier
lock date/commit was not recovered in the cross-repository review.

See [ontology and guide provenance](ONTOLOGY_PROVENANCE.md) for the dated
evidence, the distinction between the two illustrated guides, and the
remaining Word/PDF synchronization work.

See the [November 8 guide consistency review](GUIDE_CONSISTENCY_REVIEW_2026-11-08.md)
for the complete findings, proposed filenames, appendix text, and author
edit checklist. `classifier.param` is authoritative for current keyboard
shortcuts and consolidated definitions; in particular, `gni` uses **J**, not the older **Y** shown in the
PDFs. Historical source captions and superseded instructions remain evidence
of earlier guide versions, not an instruction to relabel the frozen dataset.

**Current experiment scope (2026-11-08):** David has chosen to exclude wrapper
examples and the wrapper prediction output for the MVP. The ontology's c10
definition remains historical/current annotation documentation; experiment
selection and target configuration are separate. The reviewed 3,331-entry
inventory has no `wpr` tokens or `Wrapper_Reuse` paths. This filename check
does not guarantee that no unrecognized wrapper is present in the images.
See the review for the guide examples and the exclusion-record procedure.

## Reused Manuscript Fragments in Bindings - for the short and not-quite-complete version.

~~Maybe I'll change the name to be more accurate.~~ The more accurate name, which is still not used as much as 
**R**eused 
**M**anuscript 
**F**ragments in 
**B**indings, 
(RMFB) is 
<strong>R</strong>eused <strong>I</strong>nformation <strong>B</strong>earing <strong>Wri</strong>ting <strong>S</strong>urface <strong>T</strong>races <strong>in</strong> <strong>Bin</strong>-<strong>Din</strong>-gs (rib-wrist-in-bin-din).

**Edit (2026-10-03)**: The short-form name has now been changed to RMMFB (pronounced R double-M F B,) for
**R**eused 
**M**anuscript and
**M**achine-created
**F**ragments in 
**B**indings, 

## A bit of vision

Taken from a Jupyter notebook,

https://colab.research.google.com/github/bballdave025/rib-wrist-in-bin-din/blob/main/Paper_Code_Prep_01.ipynb

whose housing repos are

https://github.com/bballdave025/rib-wrist-in-bin-din/tree/main

and

https://github.com/bballdave025/fhtw-paper-code-prep

Note that a (very drafty) draft, more of a directed steam of consciousness with vision, references, and ideas , is on my Google Drive at 

https://docs.google.com/document/d/1JAIL4PFmIm3_gScfscTj88yXKjorG7NIcXnTlT2IcSI/edit?usp=drivesdk

---

---

David BLACK, GitHub @bballdave025 ,

Working Title for Technical Paper: &quot;AI Computer Vision Methods for
Finding Information-bearing Writing Surfaces (Especially Codex Fragments) Reused in Other Codex Bindings&quot;

Working Title for <em>Fragmentology</em>
(Manuscript Studies) Paper: None Yet
(It would be nice to have some statistics.)

---

## Why these Notebooks/Drafts?

There are several reasons for writing these notebooks and doing these various visualizations. The most acceptable (I almost put that in quotation marks; I mean the most-what-employers-or-theoretical-AI/ML-people-would-like-to-hear) answers are: <br/>&nbsp;&nbsp;&nbsp;1) I want to give <strong>greater explainability of the CV model  decisions</strong>,  especially as it relates to the audience of the paper and their acceptance of a non-manual, non-human method, possibly seen as an intruder into the Manuscript Studies community. I think that if they see the model  making decisions in the same way that <em>they</em> would make decisions, they will be more likely to see it as an aide doing such things as allowing grad students to analyze fragments rather than finding them. For clarity, I mention that the audience consists of the readers of the Binding-Fragment paper to be submitted to <em>Fragmentology</em>; <br/>&nbsp;&nbsp;&nbsp;2) I want to make better decisions as to which model will most-likely make the <strong>goal of ~95% precision and ~70% recall possible on a wide variety of writing-material and binding images</strong>. The ultimate goal for (this stage of) the study is to run the algorithm over as many of FamilySearch's earliest-to-18th Century images (let's make it readable: images from the earliest records they have up to the 1700s) as possible. Through the analysis and visualization of how well the chosen model or models performs, we can have higher confidence that an eventual <strong>one run</strong> over what I'll estimate as 0.5 to 1 billion images with a thoroughly tested and understood/explainable model will <strong>suffice for at least a decade</strong>. <br/>&nbsp;&nbsp;&nbsp;3) (This is a long one.) Especially with the Grad-CAM visualizations of the salient features for model decisions, I want to have something to <strong>show to the Manuscript Studies/Fragmentology community that will get them excited</strong> about <em>helping us</em> to <em>create better training sets</em> and to <em>help create new training sets for interesting phenomena/occurences</em> (for lack of a better word describing what each of the classifications describes). I think that the best example of this is to create a model (or add to the existing model) the search for images that not only have iron-gall-ink damage to the point of going through the page (something I have tried to do without expertise), but which are at different stages<sup>\[NB5\]</sup> of the iron-gall-ink (and other corrosive dye) damage process. I'm also going to face the fact that, even as concerns the main object of study—fragments found in bindings—I'm perhaps passingly knowledgeable but by no means an expert. Seeing heat maps describing what the model thinks is most important in finding a specific images I've classified should make this a more interesting invitation, as it allows quick view of the types of phenomena such models can find in and on writing materials, bindings, etc.

For my estimate of the sum total of such documents, I make reference to the <em>Company Facts</em> page on FamilySearch [as I see it now (archived with numbers updated 2025-04-07)](https://web.archive.org/web/20250423044740/https://www.familysearch.org/en/newsroom/company-facts), which reports "5.65 Billion \[Digital Images Published\]" . For a second opinion, I've looked at the running counter of images digitized at https://www.familysearch.org/en/records/images/, which is at \[let me go take a screenshot\]

<br/>
<div>
  <img src="https://raw.githubusercontent.com/bballdave025/rib-wrist-in-bin-din/refs/heads/main/FamilySearch_5667347462_5point667-B_Images_2025-04-22T113500-0600.png"
       alt="Screenshot of family search dot org forward slash E N forward slash records forward slash images. Tab name is. QUOTE. Explore Historical Images. END QUOTE. Visible text is. QUOTE. Access billions of documents newline FamilySearch has been collecting historical documents since eighteen ninety four and currently has. Left square bracket. Transcriber's note colon. Number in short scale, i.e. without milliard, billiard, et cetera, so ten to the ninth is read billion, ten to the twelfth is read trillion, et cetera. Right bracket. five billion six hundred sixty-seven million, three hundred forty-seven thousand four hundred sixty-one images from all over the world. That makes FamilySearch one of the world's largest collections of historical documents exclamation point. END QUOTE. Bottom toolbar shows eleven colon thirty-five A M. and. four slash twenty-two forward slash two thousand twenty-five. Left Bracket. Date format is as in the stupid U S A format comma month slash day slash year. Right Bracket. An errow points from the annotated text. QUOTE. M D T. Left parenthesis. G M T minus six Right parenthesis. END QUOTE. to the time and date."
       width="500px">
</div>
<br/>

5,667,347,461 (five billion six hundred sixty-seven million, three hundred forty-seven thousand four hundred sixty-one) images. The type of binding we're seeking is most-commonly found in Western and Central Europe going into Russia and Persia, with some around the Mediterranean—including Muslim and Jewish records—the Near East, and the Americas—mostly (Catholic) South America. Since I think that records from the current United States of America probably take up at least a third of all digital images published, and Western/Central Europe <em>at least</em> one quarter of the remaining digital images, my guess is that a search in those geographical regions from the earliest date for which FamilySearch has records to 1799 will yield approximately<br/>$ \frac{2}{3} \cdot \frac{1}{4} \cdot 5.66 \times 10^{9} $ images or $ 9.45 \times 10^{8} \left(\substack{+9e8 \\ -5e9} \: \mathrm{systematic}\right) \left(\pm 0.25e9 \;  \mathrm{who} \! \cdot \! \mathrm{knows}\right) $,<br/>$ \frac{1}{6}\;\mathrm{ish} $ of the records, 500 million to 1.5 billion (again, very $ \mathrm{-ish} $).<br/>(Note that my methodology will let in records from the 1800s and even a few from the 1900s, but not on purpose.)

The current study will include around hundreds of thousands of images, with an approximate guess of half being from FamilySearch, for the intial study and publication in <em>Fragmentology</em>. This study entails at least thousands of images, up to tens of thousands, for the training, validation, and test sets. (That is, tens of thousands of images split into the three sets.)

---

#### More Notes

Blank space for notes



---

---

## Short view of classifications

### Smallest Classification Instructions — (Readable / Printable)

| c? | Classification Directory Name | Kbd 1 lett | 3 letters | Any Mnemonic Explanation | Shows Up As |
|---|---|---|---|---|---|
| c1 | Outside_Cover_Reuse | O | orc | Don't want to confuse optical character recognition, so outside reuse cover | Outside cover reuse |
| c2 | Under_Cover_Reuse | R | ucr | Initialism | undeR coveR reuse |
| c3 | Spine_Protection_Reuse | P | spr | Initialism | sPine Protection reuse |
| c4 | Front-back_Matter_Reuse | F | fmr | front matter reuse | Front-back matter reuse |
| c5 | One_Behind_Reuse  \nN.B. Won't be 'H' | H | obr | Initialism  \nTRYING WITHOUT THIS FOR FHTW 2025 | one beHind reuse |
| c6 | Cover_Wraparound_Reuse | W | cwa | cover wraparound cover | Wraparound reuse |
| c7 | Tiny_Background_Reuse | T | tbr | Initialism |  |
| c8 | Connecting_or_Guard_Reuse | C | scg | small connecting or guard | Connecting or guard reuse |
| c9 | Across_Book_Gutter_Reuse  \n(Note this includes across-book-gutter OIC; dir name to change after project) | G | abg | across book gutter | across book Gutter reuse |
| c10 | Wrapper_Reuse | 4 | wpr | wrapper | wrapper reuse (4) |
| c? | Classification Directory Name | Kbd 1 lett | 3 letters | Any Mnemonic Explanation | Shows Up As |
| %c11 | Not_In_Situ_Reuse_Cover | V | nsc | not in situ reuse cover | %%%% TO %%%% |
| %c12 | Not_In_Situ_Reuse_Front-back | A | nsf | not in situ reuse front-back | %%%% BE %%%% |
| %c13 | Not_In_Situ_Reuse_Spine_Protection | 9 | nsp | not in situ reuse (s)pine | %%% COMB- %% |
| %c14 | Not_In_Situ_Reuse_Small_Connecting_Guard | 7 | nst | not in situ reuse connecting like (s)trap; 7 like a backwards gamma -> G sound -> Guard | %%% INED %%%% |
| c15 | General_Not_In_Situ_Reuse | J | gni | general not in situ reuse; key follows classifier.param |  |
| ... | ... | ... | ... | Perhaps more, one day ... | ... |
| c101 | Multiple_Classes | = | mcl | multiple classes | multiple classes (=) |
| c102 | Multiple_Binding_Reuse_Classes | B | mbr | multiple binding reuse | multiple Binding reuse classes |
| c103 | Multiple_Mixed_But_All_Not_Binding | X | mmx | multiple mixed (the x can help you think of not binding; the word, binding, x-ed out) | multiple miXed but all not binding |
| ... | ... | ... | ... | Maybe multiple more, but idk. | ... |
| c? | Classification Directory Name | Kbd 1 lett | 3 letters | Any Mnemonic Explanation | Shows Up As |
| c111 | Fake_Out | K | fko | fake-out | faKe-out |
| c112 | Important_as_Counter_Example  \n(could also be called ... as contrast, often, has a structure that would be a class, but no information of the surface) | Z | iac |  |  |
| <sup>†</sup>~~c113~~ | <sup>†</sup>~~Somewhat_Uneasy_with_Classification_or_Hard  \n~~ ~~<sup>†</sup>[Initially considered Uneasy_with_Positive but decided wider class (possibly including negatives) with those I find or that I think the algorithm will find hard]~~\n<sup>†</sup>See description after the table, specifically _§More Notes, Edit (2026-10-03)_ | <sup>†</sup>~~H~~ | <sup>†</sup>~~suh~~ | <sup>†</sup>~~somewhat uneasy hard~~ | <sup>†</sup> |
| ... | ... | ... | ... | ... | ... |
| c121 | No_For_Binding_Reuse | 0 | nbr | no for-binding reuse | n0 for binding reuse (0) |
| c122 | No_Binding_Reuse_But_Other_Interesting_Classes | - | oic | other interesting classes | other interesting classes (-) |
| c123 | Nothing_Interesting | N | noi | nothing of interest | NothiNg iNterestiNg |
| c124 | Do_Not_Use | D | dnu | Initialism | Do not use |
| c125 | Unsure | U |  | no addition is given, so that when someone else checks the image, they can classify it however is needed | UnsUre |
| ... | ... | ... | ... | Likely not many (or none) after this. | ... |

**Notes:** Contains only the classes used for the fragments-in-bindings study for the Family History Technology Workshop in 2025. At the moment, I'm leaving the "one beHind reuse" class out of the FHTW 2025 parameter file, though that might change.

**More Notes, Edit (2026-10-03)**: The continuing studies after the inability to go to FHTW 2025 are using the same procedures as noted here, especially as work is done towards a submission to the 2026 [_Fragmentology_](https://www.fragmentology.ms/).

**†** Deprecated classification: `suh` (`c113`, _Somewhat_Uneasy_with_Classification_or_Hard_) is not part of the current RMMFB/Fragmentology-2026 (previously RMFB/FHTW2025) classification scheme. It had been omitted from the active FHTW2025 classification helper by 2025-03-01. Some historical filenames in the frozen 3,331-image corpus retain the `_suh` token; these filenames are preserved for provenance, and `suh` is ignored when deriving current labels. (Continuation of 2026-10-03 Notes)

### Meaning and combinations of `mcl`, `mbr`, and `mmx`

Clarified by David BLACK on 2026-11-05. Here, **other interesting classes
(OIC)** means phenomena beyond binding reuse, such as stitching or fingerprints.
This concept is broader than the literal `oic` filename token.

| Code | Meaning |
|---|---|
| `mcl` (c101) | At least one binding-reuse class **and** at least one other interesting class. |
| `mbr` (c102) | More than one binding-reuse class. May coexist with `mcl`. |
| `mmx` (c103) | More than one other interesting class, with **no binding-reuse class**. |
| `oic` (c122) | Other interesting class(es), with no binding-reuse class; does not identify which phenomenon is present. |

`mcl` and `mbr` may occur together, in either order: an image can show multiple
binding-reuse classes and another interesting phenomenon. `mmx` does not
combine with either `mcl` or `mbr`. An image with binding reuse and multiple
other interesting phenomena uses `mcl` (and, if applicable, `mbr`), not `mmx`.

These are meanings of the tags, not instructions to rewrite historical
filenames or directory names. The particular other phenomenon is not fully
specified by `mcl` or `mmx`: neither tag alone establishes stitching. Conversely,
the absence of a literal `oic` token does not establish the absence of
stitching or other interesting phenomena.

**Filename check (2026-11-05):** In the inspected
`consistentized_3331_dataset.txt` inventory, 28 filenames contain both `mcl`
and `mbr` (24 with `mcl` first, four with `mbr` first). None combines
`mcl` with `mmx`, or `mbr` with `mmx`. Tokens were checked in each
filename stem, separated by underscores, regardless of order or intervening
tags. This confirms the observed filename combinations, not the correctness
of every image's visual classification.

### Other classes to be used later in Manuscript Studies things (OIC)

| Possible number / Dir Name | three-letters |
|---|---|
| c50 / Stitching_Any_Type | stc |
| Should later be moved into one of the following three |  |
| c51 / Stitching_Level_1 | st1 |
| (parchment maker, basic repairs with twine, no-longer-there veil stitch holes, ... anything else I think of) |  |
| c52 / Stitching_Level_2 | st2 |
| (beyond basic twine, hole stitch, not embroidery, baseball stitch, green Vs, ... other things maybe) |  |
| c53 / Stitching_Level_3_Embroidery_etc | st3 |
| (Embroidery, in-place veils, other fancy, ... and blah and blah and blah) |  |
| c54 / Manicule | man |
| c55 / Non_Manicule_Nota_Bene | nmn |
| c56 / Fingerprint | fgp |
| (Has to have loops/whirls, or at least visual separation between the grooves ... any other details) |  |
| c57 / Hair_on_parchment | hop |
| (Meaning animal hair, like in the holes of the parchment, or even still looking like fur/wool on a used page) |  |
| c58 / Very_Visible_Watermark | vvw |
| c59 / Not_For_Binding_Reuse | nfb |
| c60 / Iron_Gall_or_other_Corrosion_Thru | igt |
| c61 / Squished_Bug_Remains | sbr |
| c62 / Alphabet_or_Pen_Trials_or_Counting | apc |

Other classification ideas, as well as more details about and several image examples for the main reuse document classifications are in the repo files

---


