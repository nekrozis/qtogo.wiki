# ADR-004: Encoding a version into a repository directory name

**Status:** Accepted (2026-10-07).

## Context

ADR-001 says a version's directory spelling belongs to the repository-facing
layer, but does not define it. Decoding is many-to-one, so encoding needs its own
rules, and the corpus is not what a first reading suggests:

- `qt6_62_preview` and `qt6_620` both decode to 6.2.0; only the suffix tells them
  apart. Encoding must choose which spelling to write.
- Twelve captured listing pages hold 269 distinct `qt*` directory names. The only
  two-digit tokens that name a release rather than a preview are 5.3.0 through
  5.9.0: `qt5_59` also appears bare, and `qt5_53` to `qt5_58` appear **only** with
  the `_src_doc_examples` extension.
- Live checks on the windows, linux and mac desktop targets confirm what the
  captured pages show: **there is no bare `qt5_53` and no `qt5_530`** — 5.3.0 to
  5.8.0 have no bare directory on those targets at all. `qt5_5100_src_doc_examples`
  does exist: 5.10.0 is spelled with four digits because dropping the patch would
  write `510`, which decodes as the one-digit-patch 5.1.0 form or collides with the
  5.10 preview `qt5_510_preview` — both wrong.
- The full distribution: 5.3.0–5.9.0 drop the zero patch (two-digit token);
  5.10.0, 5.12.0, 5.15.0 keep it (`qt5_5100`, `qt5_5120`, `qt5_5150`); Qt 6
  releases never drop it (`qt6_600`, `qt6_680`, `qt6_690`). Previews of any major
  carry only major and minor (`qt6_62_preview`, `qt5_513_preview`).
- The extension vocabulary drifts between releases: `qt6_673_msvc2022` sits beside
  `qt6_6110_msvc2022_64` — same host and target, different spelling.
- Nesting is not stable either: a version directory may hold the metadata itself,
  or a same-named child, or `<version>_<extension>` children.

## Decision

1. **One encoder, in the repository-facing package, symmetric with the decoder.**
   `EncodeVersionDirectory(version, extension)` returns `(string, error)`:
   `qt<major>_<token>[_<extension>]`. It is the only place that spells a version
   into a directory segment.

2. **The token follows the corpus distribution and one family extrapolation.**
   A preview spells major and minor only. A release of major 5 with a zero patch
   and a one-digit minor spells major and minor (`qt5_53` … `qt5_59` — which also
   replaces the earlier "exactly 5.9.0" special case, since 5.3.0–5.8.0 behave the
   same wherever they appear). Everything else writes every digit: minor takes two
   digits when it has them and the patch is always written (`qt5_5100`, `qt6_680`,
   `qt6_6110`).
   The observed family is 5.3.0–5.9.0; 5.0.0–5.2.0 lie below the corpus and are
   extrapolated from it (`qt5_50`, `qt5_51`, `qt5_52`), with no directory to
   confirm them. The failure mode of that extrapolation is benign — a name that
   does not exist surfaces as "not found" during discovery, not as a silent
   misinstall — but it is the one rule here not read directly from evidence.

3. **The extension is the caller's, taken verbatim.** The encoder never derives an
   architecture name: the vocabulary changes between releases, so a table here
   would be wrong within a release or two. Whoever knows the architecture — a
   listing, or a future map — supplies it.

4. **The encoder checks its own output by decoding it.** If
   `ParseVersionDirectory` of the produced name does not return the input's
   numbers, suffix and extension, encoding fails. The guarantee is one-way: names
   the encoder produces always decode back, while the decoder remains permissive
   on inputs no repository uses today — it reads `qt6_6810` as 6.81.0 and ignores
   a two-digit prefix major, as the reference tool does. The acceptance criterion
   is mechanical: **every captured directory name must re-encode to itself**
   (262 of the 269 captured `qt*` names decode as version directories; the probe
   round-trips every one of those 262 back to its own name, and the remaining 7
   are the `qt6_dev` channel. This check is what caught the two-digit spellings
   the first draft would have rejected).

5. **The encoder returns one segment and no path.** Candidate paths belong to the
   discovery layer as an ordered probe list — at least the three shapes the
   fixtures already cover (`<ver>/Updates.xml`, `<ver>/<ver>/Updates.xml`,
   `<ver>_<ext>/Updates.xml`), growing as upstream evolves, with the listing and
   `Updates.xml` as the authority. Shapes are probed, never frozen; that belongs
   to its own ADR and work item.

## Consequences

- The three-digit form of 5.3.0–5.8.0 differs from the reference tool, which drops
  the patch only for 5.9.0 and would write `qt5_530_src_doc_examples` — a
  directory that exists nowhere. The divergence gets its row in
  `docs/compatibility.md` in the same change that implements this.
- Versions the spelling cannot carry fail loudly rather than producing a wrong
  name: a two-digit major, or a one-digit minor with a two-digit patch (`6.8.12`,
  whose digits could decode as `6.81.2`).
- Callers compose a path from discovered segments plus host and target; they never
  assemble a version's spelling themselves. ADR-001's "the layout spells a version
  back into a path" is amended to "into a directory segment" to match decision 5.
- The decode side stays a known soft spot: it silently accepts names no
  repository uses. A monitoring probe against live listings (flag a decode whose
  major does not match the prefix digits) is recorded as a follow-up rather than
  blocked on here.

## Alternatives considered

- **A per-version special case for 5.9.0.** Rejected by the corpus: the two-digit
  spelling is a 5.x family behaviour with two-digit minor, and a special case for
  one member of the family mis-encodes the rest.
- **A hardcoded architecture table.** Rejected: the vocabulary drifts between
  releases, so the table would silently produce names no repository has.
- **Freezing the path shapes.** Rejected: nesting varies by host, target and
  version; discovery already answers it authoritatively, and the decision to
  probe rather than assume predates this ADR.
- **Writing every version as major+minor+patch.** Rejected: it writes `qt5_590`,
  which exists nowhere, and cannot produce `qt5_53_src_doc_examples` or any
  preview at all.
