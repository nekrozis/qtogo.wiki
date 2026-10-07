# ADR-004: Encoding a version into a repository directory name

**Status:** Accepted (2026-10-07).

## Context

ADR-001 says a version's directory spelling belongs to the repository-facing layer,
but does not define it. Decoding is many-to-one, so encoding needs rules of its own.
What the repositories actually contain is the constraint, and the sample is not what
a first reading would suggest.

The observed corpus — 269 captured directory names, one per line — is listed and
measured in
[the version directory corpus](https://github.com/nekrozis/qtogo/blob/main/docs/research/version-directory-corpus.md).
It shows:

- releases of Qt 5 with a one-digit minor and no patch drop the patch, and 5.3.0
  through 5.8.0 appear **only** with the `_src_doc_examples` extension — no bare
  `qt5_53`, no `qt5_530`;
- 5.10.0, 5.12.0 and 5.15.0 keep every digit, and Qt 6 releases always do;
- a preview carries major and minor only, so the suffix is the only thing separating
  `qt6_620` from `qt6_62_preview`;
- the extension vocabulary drifts between releases, and nesting is not stable.

The counts, the method and the live-page checks behind those statements live in the
corpus page, so this record does not have to be reopened when the sample grows.

## Decision

1. **One encoder, in the repository-facing package, symmetric with the decoder.**
   `EncodeVersionDirectory(version, extension)` returns `(string, error)`:
   `qt<major>_<token>[_<extension>]`. It is the only place that spells a version
   into a directory segment.

2. **The token follows the corpus and one family extrapolation.** A preview spells
   major and minor only. A release of major 5 with a zero patch and a one-digit
   minor spells major and minor (`qt5_53` … `qt5_59` — which also replaces the
   earlier "exactly 5.9.0" special case, since 5.3.0–5.8.0 behave the same wherever
   they appear). Everything else writes every digit: the minor takes two digits when
   it has them, and the patch is always written (`qt5_5100`, `qt6_680`, `qt6_6110`).

   The observed family is 5.3.0–5.9.0; 5.0.0–5.2.0 lie below the corpus and are
   extrapolated from it (`qt5_50`, `qt5_51`, `qt5_52`), with no directory to confirm
   them. The failure mode of that extrapolation is benign — a name that does not
   exist surfaces as "not found" during discovery, not as a silent misinstall — but
   it is the one rule here not read directly from evidence.

3. **The extension is the caller's, taken verbatim.** The encoder never derives an
   architecture name: the vocabulary changes between releases, so a table here would
   be wrong within a release or two. Whoever knows the architecture — a listing, or
   a future map — supplies it.

4. **The encoder checks its own output by decoding it.** If `ParseVersionDirectory`
   of the produced name does not return the input's numbers, suffix and extension,
   encoding fails. The guarantee is one-way: names the encoder produces always decode
   back.

5. **The decoder accepts only the shapes the corpus shows.** A token whose digits
   can be split more than one way — `qt6_6810`, which could be 6.8.10 or 6.81.0 — is
   refused as unrecognised rather than read as whichever split happens to fit. The
   repository layer must not transform a spelling it cannot confirm: a name that does
   not exist surfaces as "not found", while a wrong reading installs the wrong thing.
   The acceptance criterion is mechanical: **every captured directory name must
   re-encode to itself**. (Decided 2026-10-07. The decoder still reads `qt6_6810` as
   6.81.0; the change that implements this restriction lands separately, and until
   then this one item is decided and not yet in force.)

6. **The encoder returns one segment and no path.** `EncodeVersionDirectory` answers
   "how is this version spelled"; where that segment sits in the repository is
   discovery's question, and a filesystem path is the installer's. Candidate paths
   belong to the discovery layer as an ordered probe list — at least the three shapes
   the fixtures already cover (`<ver>/Updates.xml`, `<ver>/<ver>/Updates.xml`,
   `<ver>_<ext>/Updates.xml`), growing as upstream evolves, with the listing and
   `Updates.xml` as the authority. Shapes are probed, never frozen; that belongs to
   its own record and work item.

   The order of questions is therefore fixed: version → spelling → repository path →
   filesystem path. Each layer answers one, and none answers the next one's.

## Consequences

- The three-digit form of 5.3.0–5.8.0 differs from the reference tool, which drops
  the patch only for 5.9.0 and would write `qt5_530_src_doc_examples` — a directory
  that exists nowhere. The divergence gets its row in `docs/compatibility.md` in the
  same change that implements this.
- Versions the spelling cannot carry fail loudly rather than producing a wrong name:
  a two-digit major, or a one-digit minor with a two-digit patch (`6.8.12`, whose
  digits could decode as `6.81.2`).
- Callers compose a path from discovered segments plus host and target; they never
  assemble a version's spelling themselves. ADR-001's "the layout spells a version
  back into a path" is amended to "into a directory segment" to match decision 6.
- Names no repository uses are refused once decision 5 is in force, so a new
  upstream spelling arrives as a visible failure rather than as a plausible-looking
  wrong version. Widening the accepted shapes is then a corpus change: add the name,
  and the tests say what it breaks.

## Alternatives considered

- **A per-version special case for 5.9.0.** Rejected by the corpus: the two-digit
  spelling is a 5.x family behaviour with a two-digit minor, and a special case for
  one member of the family mis-encodes the rest.
- **A hardcoded architecture table.** Rejected: the vocabulary drifts between
  releases, so the table would silently produce names no repository has.
- **Freezing the path shapes.** Rejected: nesting varies by host, target and
  version; discovery already answers it authoritatively, and the decision to probe
  rather than assume predates this record.
- **Writing every version as major+minor+patch.** Rejected: it writes `qt5_590`,
  which exists nowhere, and cannot produce `qt5_53_src_doc_examples` or any preview
  at all.
- **A permissive decoder, choosing the reading that fits.** Rejected: `qt6_6810`
  would decode as 6.81.0, a version that cannot exist in the 6.8 line, and the
  mistake would surface as a failed download of the wrong thing rather than as a
  name that was not recognised.
