# Re-reading the blog's algebra and modelling claims

Review date: 2026-12-05.

## Question and coverage

This review returns to the actual posts behind the author's recollections about generalized addition, groups, ECG waves, and mathematical authority. The author's stated purpose was to record an ambitious, unfinished attempt to understand, with the expectation of returning to it later. An unfinished proposal should be assessed as a proposal; claims made along the way still need evidence.

The public WordPress backup returned **1,334 posts with 1,334 unique IDs**, across 14 API pages. Their publication fields range from 2010-05-18 to 2021-06-20. A broad search of titles, bodies, and tags selected **147 candidates**. The separate [reading register](posts.tsv) records **72 fully read post bodies**: 71 candidates and the additional Nash/Nasar quotation recalled in earlier discussion. It distinguishes original essays, proposals, quotations, bookmarks, and incidental matches. Full-body reading means the post's text; it does not imply that every embedded image, video, or linked work was inspected. Retrieving a post is not the same as reading it.

These are the surviving versions. The API's publication and modification fields are preserved, but neither establishes an archived version from the displayed publication date. Several posts contain later links. Selected original Tumblr pages were checked alongside the backup; this is **not a complete inventory of the original Tumblr, deleted posts, or later material**. Different URLs and duplicate posts are not silently treated as independent essays.

- [Corpus index](corpus-index.tsv): metadata and a SHA-256 fingerprint of each returned HTML body; no full-text republication.
- [Candidate register](candidate-posts.tsv): the broad search results, including false positives.
- [Reading register](posts.tsv): what was read and what kind of claim it contains.
- [Acquisition receipts](acquisitions.tsv): the 14 API responses, counts, sizes, and hashes. These identify the acquired responses; they are not preserved response files in this repository.
- [External sources](sources.tsv), [citation relationships](citation-edges.tsv), and [access attempts](attempts.tsv).

The initial search combined group/group theory/semigroup/SNAG/Rhodes, associativity/commutativity/octonion/coproduct/biproduct, addition/adding/vector space, category theory/Grothendieck, and the recalled names and ECG terms. A second body search for group theory, semigroups, Lie groups, commutativity, associativity, Rhodes, automorphisms, and isomorphisms found no additional matches outside the candidate set. Keyword coverage is not exhaustive conceptual coverage.

## 1. The ECG recollection points to two connected discussions

The recalled ECG diagram is in [“Hey! I made you some Wiener processes!” (7 September 2011)](https://isomorphismes.wordpress.com/2011/09/07/wiener-processes/). The post experiments with stochastic recurrences and graphs, including an attempt to imitate heart-monitor traces. It acknowledges difficulty. It documents experiments in generating visually suggestive traces, without claiming a fitted or validated physiological model.

The embedded Wikipedia image can be traced to [QRS_nomenclature.svg](https://commons.wikimedia.org/wiki/File:QRS_nomenclature.svg). It illustrates alternative QRS morphologies and their names. The picture does not supply a basis of component functions, an additive decomposition of a heartbeat, or a generative law.

The generalized-addition explanation appears more directly in [“Vectors” (26 October 2010 in the WordPress record)](https://isomorphismes.wordpress.com/2010/10/26/vectors/) and the [matrix/linear-transformation post (13 October 2011)](https://isomorphismes.wordpress.com/2011/10/13/matrices-linear-algebra/). The latter has the title “Linear Transformations will take you on a Trip...” on [Tumblr](https://isomorphismes.tumblr.com/post/11407834056/matrices-linear-algebra); the backup's title field is empty.

“Vectors” puts functions and signals alongside desires, intentions, poems, and actions. The matrix post develops concrete geometric examples and then carries the language of addition into other domains. These passages invite a particular check: **which operation was actually defined, which laws were established, and what justified the interpretation?** A binary operation alone does not make a vector space. Vector addition, composition of transformations, and constructions combining objects need their own specifications.

For signals on a common time domain, pointwise addition is a perfectly definite construction. It does not establish that the sum of two possible ECG traces is itself a possible physiological trace, or that the construction answers a clinical question. For aligned, nonconstant sample vectors, Pearson correlation is the cosine of the angle between their centered versions under the ordinary Euclidean inner product. Sampling and alignment remain modelling choices.

The newly located [ECGSYN project](https://physionet.org/content/ecgsyn/1.0.0/) gives a concrete comparison: an explicit dynamical generator with adjustable waveform and timing parameters, offered for assessing signal-processing methods. It is a **new comparison source**, not a recovered source used by the blog, and its existence alone does not demonstrate clinical benefit.

## 2. Some posts supply checkable algebra and then propose applications

[The identity-matrix post (27 June 2012)](https://isomorphismes.wordpress.com/2012/06/27/identity-matrix-in-r-cran-statistical-language/) exhibits a cyclic permutation matrix, its powers, arithmetic modulo seven, and roots of unity. The comparison can be checked directly. The subsequent metabolic interpretation is a further modelling proposal. The post itself notices how mathematical presentation can confer authority.

[“What is group theory?” (25 March 2013)](https://isomorphismes.wordpress.com/2013/03/25/group-pentagon/) similarly gives a repeatable exercise with reflections of a pentagon. Its broader aspiration to a classification of possible actions needs a representation of the particular actions in question. A valid composition calculation does not by itself supply that representation.

[“Automorphisms” (10 March 2013)](https://isomorphismes.wordpress.com/2013/03/10/automorphisms/) makes the incompleteness explicit. It starts from questions about fair exchange and contribution, explains transformations, and leaves much of the application for later. That is evidence of the intended research programme. Assessing it as if it claimed to have solved those social questions would misread the post.

The remaining task is to keep the original question visible through each mathematical step. What does the representation retain? What does it discard? What would an invariant tell us about the original problem? A theorem can be correct while the choice of representation, or the inference back to the world, remains unsupported.

## 3. The blog already criticizes the assumptions it sometimes adopts

The relevant tension occurs within the surviving blog, rather than only between a credulous younger author and a skeptical later one.

- [“Irrationality in Economics, and ‘Subjective Probability’” (6 October 2011)](https://isomorphismes.wordpress.com/2011/10/06/subjective-probability-irrationality-in-economics/) objects to imposing mathematically convenient requirements on people and then using departures from them to diagnose irrationality. Its date field is one week before the expansive matrix post.
- [“Emotion Zero” (13 April 2012)](https://isomorphismes.wordpress.com/2012/04/13/emotional-zero-vector-size-distance-addition/) questions points, distances, dimensionality, addition, and the choice of a neutral emotion. It distinguishes demanding justification from producing a counterexample. Its proposed alternatives are also provisional. The underlying psychological sources would still need inspection: displaying a diagram in coordinates does not automatically assert that every vector-space operation has psychological meaning.
- [“Geometry of the Nielsen PRIZM” (13 November 2012)](https://isomorphismes.wordpress.com/2012/11/13/nielsen-prizm/) proposes alternative geometries but expressly lacks the data to show that they improve the model or reduce advertising waste. Its conjecture about the designers' mathematical ignorance is not established by examining their diagram.
- [The economic-theory programme (29 July 2012)](https://isomorphismes.wordpress.com/2012/07/29/my-theory-of-economic-theory/) proposes multiscale transaction structures, sheaves, and cohomology while repeatedly declaring limited understanding and unfinished work. Its argument that greater abstraction means fewer assumptions and therefore greater real-world applicability requires a separate check. A particular weakening of assumptions may broaden a theorem's scope; introducing a new abstract structure may also introduce new modelling commitments.

These passages support the author's present description of the project as exploration. They also identify propositions that can be examined without pretending that the project had already delivered its hoped-for results.

## 4. A concrete historical attribution inside the blog

[“The Wild Prologue” (9 August 2011)](https://isomorphismes.wordpress.com/2011/08/09/semigroups/) contains the sentence: “Aristotle observed that time obeys the associative law.” No Aristotle work, passage, translation, or intermediary citation is supplied for that sentence. Its location in a discussion of John Rhodes supplies a trail to investigate, not proof that the wording or attribution came from Rhodes.

The same post expressly challenges Rhodes's wider conclusions. It asks whether a semigroup models our understanding or the physical world's development and objects to claims about science and religion. It is not unqualified endorsement.

The Aristotle attribution belongs beside the existing [Graves–Hamilton associativity dossier](../associativity-octonions/README.md). The latter distinguishes using a law, formulating or naming it, encountering a multiplication that violates it, and recognizing its importance. Its inspected July 1844 letter excerpt supports Hamilton's recognition of failure for Graves's octaves; it does not settle the first recognition of associativity anywhere. The blog's Aristotle attribution is equally unable to settle that question without a document.

The existing [Gruppenpest dossier](../gruppenpest/README.md) likewise concerns identifiable disputes over group-theoretic methods in quantum physics. The label alone does not establish who objected to what, or prove a verdict about every use of groups.

## 5. Two remembered passages now have identifiable sources

### Peter Freyd

The remembered foreword matches **Peter Freyd, *Abelian Categories*, the new foreword dated 19 November 2003 for the TAC reprint**. It is not a new second-edition preface. In the [standalone foreword](https://tac.mta.ca/tac/reprints/articles/3/foreword.pdf), page 4, under “Pages 85–86,” Freyd says: “I had (correctly) predicted that the controversy would evaporate”.

The referred [book passage](https://tac.mta.ca/tac/reprints/articles/3/tr3.pdf), printed pages 85–86, concerns the set–class distinction and the set-sized solution-set condition for the adjoint functor theorem. The foreword also points to a failure of existence when the condition is omitted. Thus there is an identifiable mathematical dispute to assess. The claim that a controversy disappeared does not itself establish the mathematical position, and neither passage supplies evidence of external practical utility. Matching the wording does not recover which copy the author previously read or shared.

### Robert Aumann

The medical-school anecdote appears in [Sergiu Hart's 2005 interview with Aumann](https://math.huji.ac.il/~hart/papers/md-publ-aumann.pdf), printed page 687, and in Aumann's [“Pure Science and Applied Science” (2011)](https://www.rmmj.org.il/issues/3/21/manuscript). Its subject is **knot theory**, including linking numbers, rather than a game-theoretic treatment being taught in medicine.

The account reports both medical-school teaching and the grandson's explanation connecting knots with DNA and disease. It does not document a biomedical result obtained using Aumann's particular thesis theorem, or provide an independent clinical evaluation. It is therefore a source for the anecdote and his argument about pure and applied science; it is insufficient evidence for those stronger application claims. The exact version previously encountered by the blog author remains unknown.

### Darrigol as a related historical trail

Olivier Darrigol's *Worlds of Flow: A History of Hydrodynamics from the Bernoullis to Prandtl* (2005), especially its preface, is a strong lead for the hydraulicians/hydrodynamicists recollection. The publisher record and an indexed excerpt were located; the complete preface was not acquired in this pass. It remains an explicitly limited lead, not a recovered personal citation or a substitute for reading the case histories.

## 6. What returning to the original questions requires

The relevant distinctions are between a construction, a demonstrated property, an interpretation, a proposed use, and evidence that the use succeeded. They can coexist in one post and should be assessed sentence by sentence.

| Original concern | A useful retrospective check |
|---|---|
| Can signals, feelings, or actions be added? | State the objects and operation, establish the applicable laws, and examine what the result means in that domain. |
| Can a more abstract language improve an economic or social model? | Identify a concrete question or measurement it changes, the assumptions it requires, and evidence against which the result can fail. |
| Does a familiar diagram impose unjustified structure? | Inspect the original model's intended claims; separate the picture's layout from asserted metric, additive, or causal structure. |
| Why were these laws or methods accepted? | Locate documents, participants, alternatives, and reasons; curricular adoption is evidence of adoption. |
| Does an author answer the question posed? | Compare the question with the actual evidence offered, irrespective of credentials or professional role. |

A categorical universal property can characterize a construction relative to a chosen category and its maps. It does not itself decide whether that category represents the phenomenon appropriately. The same limitation applies to an elementary matrix model. A more abstract language may suggest a representation or expose consequences of one. Its mathematical properties do not by themselves establish that the representation fits the phenomenon.

The review preserves the original ambition and its unresolved questions. It does not treat a tractable theorem, a publishable subproblem, curricular acceptance, or professional status as an automatic answer to them. Practical work also needs evidence of what was actually done and whether it worked.
