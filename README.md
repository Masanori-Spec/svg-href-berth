# SvgHrefBerth

[配布ZIPをダウンロード](./SvgHrefBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Reversible, offline SVG link compatibility synchronization.**

日本語 README（配布ZIP内: README.ja.md） · Verification（配布ZIP内: docs/verification.md） · [MIT](LICENSE)

One static vector artwork can render differently between older Qt SVG applications and SVG2-aware readers. W3C SVG2 §16.1.6 gives unnamespaced href priority when both href and XLink href occur. SVG 1.1 used XLink href. In our synthetic test, a red shape selected by href was rendered blue by Qt5 when xlink:href selected a blue shape; href-only inherited gradients were transparent in Qt5 while Inkscape rendered them correctly.

SvgHrefBerth makes both spellings point to the same target using SVG2 precedence, edits only exact byte spans, and produces a new candidate plus an inverse receipt. It neither expands artwork nor rasterizes it.

This policy chooses the SVG2 effective reference even if the document declares SVG 1.1 or a legacy reader previously displayed a different target. If that older rendering is your intended artwork, do not use this transformation. Inspect reports both original values. This is a compatibility tool for a narrow static subset, not a universal converter or SVG validator.

## Quick start

Python 3.10+ standard library, offline. Optional native tests use already installed readers.

~~~sh
python3 svg_href_berth.py inspect examples/native/use-conflict-modern-first/source.svg
python3 svg_href_berth.py sync examples/native/use-conflict-modern-first/source.svg result.svg receipt.json
python3 svg_href_berth.py restore result.svg receipt.json original.svg
~~~

Inspect prints JSON without writing files. Sync writes a fresh candidate and receipt. Restore verifies the identities and reproduces the exact original bytes. Existing output paths, input/output overlap or mismatching receipts are rejected. Exit 0 means READY, UNCHANGED or RESTORED; exit 2 means HOLD. Receipt hashes are reproducibility data, not authentication.

## Supported subset

- UTF-8 XML 1.0, unprefixed SVG elements with default SVG namespace on root; optional conventional root xmlns:xlink. A missing XLink namespace is added once if necessary.
- One optional earlier root defs. Use can target only a direct basic rect/circle/ellipse/line/polyline/polygon/path. linearGradient and radialGradient link only to an earlier same-type direct gradient. Both original spellings, if present, must name valid earlier definitions via literal ASCII #ID. This avoids cycles and forward-link differences.
- Root and nested rendered groups, simple shapes, gradient stops, title/desc and permitted static presentation attributes. Fill/stroke may be literal colors or an earlier direct gradient via url(#ID).
- Legacy-only gains modern href; modern-only gains XLink href; conflict replaces only the XLink value. All non-target bytes, including geometry, stop lists, IDs, comments, quotes, whitespace and Unicode title/description, are preserved. SHA-256 identifies source and candidate.

HOLD: missing/duplicate or incompatible IDs, forward references, cross-type gradient inheritance, external or nonliteral fragments, XML Base, nested/alternate namespaces, DTD, processing instructions, CSS/style/class, all other elements/attributes including pattern, image, text/textPath, symbol, script or animation. Limits: 2 MB, 10,000 elements, depth 48. The profile is not a complete SVG syntax or rendering validator. Qt5 lacks pattern support, which reference synchronization alone does not fix.

## Measured results (all synthetic)

| Check | Result |
|---|---:|
| Independent source/expected constructor | 1,100 cases (916 changed, 184 unchanged) |
| Effective local references | 5,346 |
| Conflict / modern-only / legacy-only / dual | 1,126 / 1,168 / 1,127 / 1,925 |
| Exact byte patches | 3,454 |
| Original bytes restored | 2,097,402 |
| Input / receipt HOLD cases | 50 / 15 |
| CLI cases | 17 |
| Actual native render loads | 144 (18 cases × 4 variants × 2 readers) |
| Qt 5.15.15 source mismatches | 14,000 pixels in 10 cases |
| Qt 5.15.15 candidate mismatches | 0 pixels |
| Inkscape 1.4 source / candidate mismatches | 0 / 0 pixels |

Each reader is compared to its own independently expanded literal geometry or gradient stops at 72×48 or 144×96, 155,520 pixels per variant per reader. Candidates equal references; restored sources equal originals. Nonuniform gradients with partially transparent stops are tested. No claim of cross-reader antialias/interpolation equivalence, arbitrary SVG support or perfect knowledge of the author's intent.

Representative actual PNGs and all measured RGBA hashes are included in examples/native. Formal evidence and official sources: docs/verification.md. No external artwork, fonts, audio or personal data.

~~~sh
python3 -B tests/test_oracle.py oracle-new
python3 -B tests/test_cli.py cli-new
# Optional native tests: existing Inkscape, PyQt5/QtSvg and Pillow
QT_QPA_PLATFORM=offscreen /usr/bin/python3 -B tests/test_native.py native-new
sh tests/verify_release.sh replay-new
~~~

Use fresh output directories. No third-party source or binary is redistributed; native readers remain under their own licenses.
