# Neusis

Neusis is a typeface drawn with a ruler and a compass, on the angles of a nine-sided figure. It has a Roman and
an italic, each in every weight from ExtraLight (200) to Bold (700), with an optical size axis from
9 to 12 point. Toward 9 point, thin strokes grow stronger and the Roman capitals gradually
return to the stroke weight of the lowercase.

Try the fonts and browse the specimens at [neusis-type.com](https://neusis-type.com).

**[Neusis-1.006.zip · 5.57 MB](https://raw.githubusercontent.com/huntrontrakkr/neusis/main/documentation/downloads/Neusis-1.006.zip)** · [Neusis-SVG-1.006.zip · 16.10 MB](https://raw.githubusercontent.com/huntrontrakkr/neusis/main/documentation/downloads/Neusis-SVG-1.006.zip) · [Release notes](https://github.com/huntrontrakkr/neusis/releases) · [SHA-256 checksums](https://raw.githubusercontent.com/huntrontrakkr/neusis/main/documentation/downloads/SHA256SUMS.txt)

![Proof - alphabets](documentation/Proof%20-%20alphabets.png)

![Proof - weights](documentation/Proof%20-%20weights.png)

Version 1.006. Designed by Wade Hunter.

## The fonts

| Folder | What is in it |
| --- | --- |
| `fonts/variable` | Neusis and Neusis Italic as variable fonts. Install these. |
| `fonts/static` | The same two styles as 10 separate files, 5 weights each. |
| `fonts/web` | WOFF2 files and `neusis.css`. |

Install one set only. The variable and the static fonts share the family name, and with both installed an app
picks between the duplicates.

In 1.006 the text is more even: the italic's round letters are a little heavier, and its *t* and *s* and the
Roman *s* are lighter. The curves are smoother at large sizes, and the italic's apostrophes, quotes, hyphens and
other signs stand evenly between the letters. For a longer flag on the numeral 1, turn on `cv11`. It works with
proportional and tabular figures.

The Roman has 925 glyphs for 600 characters, the italic 1311 for
600. The OpenType features, by their tags: `c2sc`, `ccmp`, `cv01`, `cv03`, `cv04`, `cv07`, `cv08`, `cv09`, `cv10`, `cv11`, `dnom`, `frac`, `kern`, `locl`, `mark`, `mkmk`, `numr`, `sinf`, `smcp`, `ss01`, `ss02`, `ss03`, `ss04`, `ss05`, `ss06`, `ss07`, `ss08`, `ss09`, `ss10`, `ss11`, `ss12`, `ss13`, `ss14`, `ss15`, `ss16`, `ss17`, `ss18`, `ss19`, `ss20`, `subs`, `sups`, `tnum`, `zero`.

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
