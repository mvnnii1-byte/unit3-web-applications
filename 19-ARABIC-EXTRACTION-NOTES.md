# Arabic extraction note (read before re-extracting)

The Explanation Book's Arabic PDF stores its text layer in **visual order, not reading
order**. That is faithful to how the PDF draws the glyphs, but it means any line that
mixes Arabic with Latin words or digits comes out of a normal text extraction either
scrambled or mirrored: "(request)" becomes "(68010651)", "(response)" becomes
"(©6500075))", and bracket pairs land on the wrong side of the phrase.

The extraction used for this site was faithful to that source; the source itself is
inverted. Any future re-extraction from that PDF must reverse the runs before the text
is used, and multi-run lines that mix Arabic with Latin or numbers should be rebuilt from
the book's own visible page rather than trusted from the text layer.

The Arabic panels in `content/*/blocks_final.json` were repaired from a reviewed file of
per-panel corrections. Do not machine-translate or re-flow them.
