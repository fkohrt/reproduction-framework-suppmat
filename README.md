# Supplementary Material

__To “A conceptual framework for computational reproductions: Formal definitions and epistemic functions” by Florian Kohrt, Filip Melinscak, Richard McElreath, and Felix D. Schönbrodt__

This is the supplementary material to the article “A conceptual framework for computational reproductions: Formal definitions and epistemic functions” by Florian Kohrt, Filip Melinscak, Richard McElreath, and Felix D. Schönbrodt. It consists of a reproduction report template (S1) and the accompanying VAST displays ([Leising et al., 2023](https://doi.org/10.15626/MP.2021.2911)) for certain statements in the article (S2 through S16). The authors would like to thank Daniel Leising for the following helpful description of VAST displays.

## Contents

- S1: Reproduction report template
- S2: Descriptions describe computations
- S3: Inferring computations from descriptions
- S4: Computational choices
- S5: Source code
- S6: Coherence of descriptions
- S7: Data
- S8: Computation
- S9: Result
- S10: Original author → _in natura_
- S11: Original author → _in silico_
- S12: Reproducer → Re-execution reproduction
- S13: Reproducer → Re-implementation reproduction
- S14: Reproducer → Re-collection reproduction
- S15: Faults → _in natura_
- S16: Faults → _in silico_

## Description of VAST displays

VAST comprises a set of rules for expressing the content of narratives more formally in a graphical display. In VAST, concepts are properties that may apply to objects to varying degrees and are depicted by frames. There may be *if*-*then* relationships of different qualities and strengths between concepts, depicted by arrows.

For example,

- _if_ concept D applies to an object, _then_ this object is likely to be named (n) “dog”.
- _if_ concept D (named “dog”) applies to an object, _then_ this implies (i) that concept A (named “animal”) also applies to this object.
- _if_ concept M (named “height measured in meters”) applies to an object to some degree, _then_ one may deduce the extent to which concept C (named “height measured in centimeters”) applies to the same object by way of a mathematical transformation (t).
- _if_ concept S (named “smokes”) applies to an object (e.g., a person), _then_ this is a cause (c) for the fact that concept L (named “has lung cancer”) may also apply to the same object some time later.
- _if_ concept C (named “has a college degree”) applies to an object (e.g., a person), _then_ it may be predicted (p) that concept P (named “has parents who have college degrees”) also applies to the same object.
- _if_ concept NA (named “has no alibi”) applies to an object (e.g., a person), _then_ it may be reasoned (r) that concept G (“is guilty”) also applies to the same object.

The VAST system includes rules for expressing the extent to which a concept _is_ applicable to a given set of objects (depicted as a pentagonal shape with “IS”) and the extent to which a concept _ought_ to be applicable. In contrast to imagined concepts, measurable concepts are displayed with a thick black edge on one side. Finally, the VAST system also allows for specifying _who_ holds a given set of views (“perspective”, shown as an ellipsis) and for treating any combination of the aforementioned elements as a higher-order concept of its own.

We deviated from the official VAST guidelines in the following way: As a shorthand, we use the notation “concept\<N\>” to mean any `concept0`, `concept1`, `concept2` etc. Also, the VAST displays in S10 through S16 display an example of a particular work and various reproductions, rather than universal relationships.

## License

This supplementary material is available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

