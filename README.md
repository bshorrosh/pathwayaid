<img src="site/favicon.svg" width="72" alt="PathwayAid logo">

# PathwayAid

**Pathway figures from plain text.** Write the reactions, and PathwayAid arranges and draws the figure.

**[Open PathwayAid](https://bshorrosh.github.io/pathwayaid/)**: it runs in your browser, with nothing to install and no account.

## An example

This text:

```
direction TB
compartment Mitochondrion
  m0[Oxaloacetate] --> m1[Citrate] : CS (in: Acetyl-CoA H₂O; out: CoA)
  m1 --> m2[Isocitrate] : ACO
  m2 --> m3[α-Ketoglutarate] : IDH (in: NAD⁺; out: NADH CO₂)
  m3 --> m4[Succinyl-CoA] : KGDH (in: CoA NAD⁺; out: CO₂ NADH)
  m4 --> m5[Succinate] : SCS (in: GDP Pi; out: GTP CoA)
  m5 --> m6[Fumarate] : SDH (in: FAD; out: FADH₂)
  m6 --> m7[Malate] : FH (in: H₂O)
  m7 --> m0 : MDH (in: NAD⁺; out: NADH)
end
```

draws this figure:

![The TCA cycle, drawn by PathwayAid](tca-cycle.svg)

## What it does

- **Arranges the figure for you:** chains, branches, cycles and compartments. You can also place things yourself.
- **Shows the values it chose:** the place of each molecule and the spacing. Copy them into your text to [adjust the figure by hand](https://bshorrosh.github.io/pathwayaid/site/dynamic.html#take-over-a-dynamic-figure).
- **Knows the parts of a pathway:** enzymes, cofactors, transporters, membranes, and steps in an enzyme's mechanism.
- **Draws as you type:** change the text, and the figure follows.
- **Downloads your figure as SVG or PNG:** SVG to edit it later or print it at any size, PNG for slides and documents.
- **Keeps your work private:** the drawing is done in your browser. Your text and figures are never sent to a server.

The site has over 70 examples to start from, and a [guide](https://bshorrosh.github.io/pathwayaid/site/start.html) to the text.

## In progress

Drawing figures from the command line, in your own web page, and in Markdown files.

## Questions and problems

Open an [issue](https://github.com/bshorrosh/pathwayaid/issues). It helps to include the text of your figure.

## Copyright

© 2026 Basil Shorrosh. All rights reserved.

PathwayAid is free to use on its site, and the figures you make with it are yours. This repository holds the finished site, not its source code. The licenses of the packages it includes are in [site/licenses.txt](site/licenses.txt).
