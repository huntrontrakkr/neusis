# Neusis

Neusis is a typeface drawn with a ruler and a compass, on the angles of a nine-sided figure. It has a Roman and
an italic, each in every weight from ExtraLight (200) to Bold (700), with an optical size axis from
9 to 12 point that makes the thin strokes heavier for small text.

![Proof - alphabets](documentation/Proof%20-%20alphabets.png)

![Proof - weights](documentation/Proof%20-%20weights.png)

Version 1.000. Designed by Wade Hunter.

## The fonts

| Folder | What is in it |
| --- | --- |
| `fonts/variable` | Neusis and Neusis Italic as variable fonts. Install these. |
| `fonts/static` | The same two styles as 10 separate files, 5 weights each. |
| `fonts/web` | WOFF2 files and `neusis.css`. |

Install one set only. The variable and the static fonts share the family name, and with both installed an app
picks between the duplicates.

The Roman has 918 glyphs for 600 characters, the italic 1314 for
600. The OpenType features, by their tags: `c2sc`, `ccmp`, `cv01`, `cv03`, `cv04`, `cv05`, `cv06`, `cv07`, `cv08`, `cv09`, `cv10`, `dnom`, `frac`, `kern`, `locl`, `mark`, `mkmk`, `numr`, `sinf`, `smcp`, `ss01`, `ss02`, `ss03`, `ss04`, `ss05`, `ss06`, `ss07`, `ss08`, `ss09`, `ss10`, `ss11`, `ss12`, `ss13`, `ss14`, `ss15`, `ss16`, `ss17`, `ss18`, `ss19`, `ss20`, `subs`, `sups`, `tnum`, `zero`.

## Sources

`sources` holds the masters as UFOs and a designspace for each style, with the weight and the optical size axes.
They are written by the same build that makes the fonts and are not edited by hand: every letter is constructed
with a ruler and a compass from a written score, and the build fits the curves stored here to that construction.

The masters are named by the weight each was drawn at (200, 300, 400, 560, 640). The fonts give those drawings the usual numbers
(200, 300, 400, 600, 700). 8 glyphs are made by the build's last step from others and are in the fonts only: `Oslashacute`, `Oslashacute.sc`, `caron.side.case`, `iogonek.dotless`, `oslashacute`, `oslashacute.cornered`, `uni1ECB.dotless`, `uni25CC`.

## Licence

Copyright 2026 The Neusis Project Authors (https://github.com/huntrontrakkr/neusis).

This Font Software is licensed under the SIL Open Font License, Version 1.1. The licence is in `OFL.txt` and is
also available with a FAQ at https://openfontlicense.org. You may use the fonts, share them and change them.
