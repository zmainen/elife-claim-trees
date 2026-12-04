# elife-claim-trees

Claim graphs for eLife papers: what a paper claims, the evidence it offers for each claim, the
alternatives it rules out, and how these connect. A prototype built with eLife.

## What this is now

The project has two lines of work, both in this repository, with the code that produces them in
[zmainen/claim-graphs](https://github.com/zmainen/claim-graphs).

**MIRA graphs (the current focus).** eLife Pathways reads graphs in
[MIRA](https://github.com/mira-science/schema), a shared schema for questions, claims, evidence
and studies. For Gädeke et al. 2026 (eLife 105391, the paper eLife chose to start with) we built a
MIRA graph with Claude, node by node, reviewed by Zach Mainen: 97 nodes and 162 edges, every node
anchored to a passage copied character for
character from the paper, every figure panel accounted for. It shows the paper's questions, the
hypotheses it set out to test, the findings and the evidence for each, the checks that protect
them, the rival explanations the paper argues against, and the work it leaves open. eLife Pathways
already shows a MIRA graph from our earlier corpus export on a claims-tree page linked from the
paper's page; we shared the hand-built graph with eLife in November 2026. It adds four subclasses to MIRA (Hypothesis, Alternative,
Check, Cited), defined in claim-graphs'
[MIRA profile](https://github.com/zmainen/claim-graphs/blob/main/docs/schema-mapping/mira-profile.md).
We are now building a staged pipeline that produces such graphs without a person writing them,
and measuring it against the hand-built graph.

**The claim-tree corpus (where the project started).** Ten eLife papers (and two versions of one
bioRxiv preprint, kept as method examples), each read into claim files with typed relations by a
pipeline of language-model calls, published on the
[site](https://zmainen.github.io/elife-claim-trees/). This corpus is model output that, a handful
of recorded decisions aside, no person has checked (below).

## Start here

| To see | Go to |
|:--|:--|
| Gädeke's MIRA page on eLife Pathways | [epp.elifepathways.org/mira/105391](https://epp.elifepathways.org/mira/105391) |
| The Gädeke graph's files: builder, working JSON, MIRA JSON-LD, verification | [`runs/gadeke-2026-guilt-insula/mira-hand/`](runs/gadeke-2026-guilt-insula/mira-hand/README.md) |
| The first de novo run, compared with the hand-built graph on its evidence | [`runs/gadeke-2026-guilt-insula/mira-denovo/`](runs/gadeke-2026-guilt-insula/mira-denovo/README.md) |
| The MIRA community extractor's runs, our baseline | [`runs/gadeke-2026-guilt-insula/mira-baseline/`](runs/gadeke-2026-guilt-insula/mira-baseline/README.md) |
| How the MIRA work is run, and what is left | claim-graphs [`docs/mira-track.md`](https://github.com/zmainen/claim-graphs/blob/main/docs/mira-track.md) |
| The claim-tree corpus, browsable | [the site](https://zmainen.github.io/elife-claim-trees/) |
| The claim files themselves | [`claims/`](claims/), format in [`docs/claim-format.md`](docs/claim-format.md) |

## What a person has checked

- **The hand-built Gädeke graph** was built with Claude, node by node, against the paper as
  eLife Pathways serves it (Reviewed Preprint v2), and reviewed by Zach Mainen; some judgement
  calls are still open (listed in its README). Its builder refuses to emit a graph in which any
  anchor is not verbatim in the text or any edge breaks MIRA's grammar, and reports any figure
  panel left unaccounted for (none is); every node and edge passes the verifier. The paper's
  authors have not reviewed it.
- **The de novo runs** are model output, unadjudicated: their value is how far they reproduce the
  hand-built graph.
- **The claim-tree corpus** was produced by language models, and apart from a handful of recorded
  gap-claim decisions no person has verified any of it. Claims are found by three model calls and reconciled by a fourth; the relations between them
  are inferred by a fifth; the review gate the methodology specifies is passed either by another
  model or not at all. The `agent:` field on a verification record names the agent that ran the
  script, not a person who checked the result. Read it as a draft annotation layer, not as
  adjudicated output; [`docs/method.md`](docs/method.md) § 3 says exactly which steps are model
  calls.

## Where it started

The project began from one observation: a paper's claims are embedded in prose, attached to
figures that bundle several results, and severed from the code and data that produced them. A
figure is too coarse a unit and a single statistic too fine; the natural unit is the result one
analysis produces, tied to its data and code. Kenneth's formulation from our first meeting: **the
unit of publication is not a figure or a statistic — it is a computer program.** A claim is a
computation, inputs and transformation and output, and a paper that cannot express its claims in
that form makes assertions that cannot be independently checked.

That argument shaped the claim-tree corpus, where each claim is a Markdown file stating one
proposition, the panel and paper that assert it, and typed relations to the claims it depends on.
The relation vocabulary has grown since; it is defined in claim-graphs'
[`docs/vocabulary.md`](https://github.com/zmainen/claim-graphs/blob/main/docs/vocabulary.md). The
MIRA work keeps the same commitments, a verbatim anchor for every claim and evidence tied to its
figure panel, inside a schema other platforms read. Tying each claim to the code and data behind
it remains the part not yet built.

## Status

**MIRA graphs.** The hand-built Gädeke graph is at version 1.1.1 (versions and changes in
[`runs/gadeke-2026-guilt-insula/mira-hand/CHANGELOG.md`](runs/gadeke-2026-guilt-insula/mira-hand/CHANGELOG.md)).
The staged de novo pipeline has run once on Gädeke; a later check found its stage prompts carried
examples from this paper, so that run was not fully blind, and the prompts are being revised. A
second paper (Headley) is next.

**Claim-tree corpus.** Working prototype. The published corpus is **10 eLife papers, 289 claims
(wholes; the 4 parts are counted separately), 916 typed relations**; two further claim trees are
versions of one bioRxiv preprint, kept as method examples and never folded into the corpus totals.
Public site at
https://zmainen.github.io/elife-claim-trees/ (eLife papers only).

Figures on the site are generated — `scripts/corpus_facts.py` counts the claim files and the
pages substitute `{{token}}`, so a number in prose cannot drift from the corpus because it is
not in the prose. This README is not built that way, so treat it as the one place a count can
go stale; `python3 scripts/corpus_facts.py --print` (with the machinery environment, `eval
"$(make env)"`) is authoritative. It last went stale at 289/913, against a corpus holding
289/916.

Full methodology at `docs/method.md`, claim format at `docs/claim-format.md`, cost estimate
for 3000-paper scaling at `docs/cost-estimate.md`.

## Setup

This repository is the corpus. The code that produces it is
[zmainen/claim-graphs](https://github.com/zmainen/claim-graphs), which knows nothing about
eLife, and which this repository checks out beside itself:

```bash
git clone https://github.com/zmainen/elife-claim-trees
git clone https://github.com/zmainen/claim-graphs      # a sibling, not a submodule
cd elife-claim-trees
pip install -r requirements.txt -r ../claim-graphs/requirements.txt
make check
```

`../claim-graphs` is the default; `make CLAIM_GRAPHS=/elsewhere` overrides it, and every
target and script honours that. If the checkout is missing, the error says so by name rather
than failing somewhere downstream.

"Beside this repository" is resolved by asking git for the real checkout, not by counting `..`
from the working directory — so it is the same directory whether you are in a plain clone or
in a git worktree. Before that, a worktree resolved the default to a sibling of the *worktree*,
which never exists: `make env` and `make machinery-check` named two different wrong paths and
`npm run dev` died before Astro started.

`.claim-graphs-sha` records the machinery commit this corpus's committed artifacts were
produced by. `make machinery-check` compares it with what is checked out and fails on a
mismatch, so upgrading the machinery is a deliberate act — re-run the layers and update the
pin in the same commit — rather than a diff nobody can explain. CI checks the machinery out
at that SHA, so the pin is tested on every pull request.

## Producing and exporting a claim tree

A layer is run by the machinery's `scripts/pipeline.py`, which walks the declaration in the
machinery's `pipeline/layers.yaml` to find what the layer you asked for still needs, runs each
one, and records every run in this repository's `runs/<paper>/ledger.jsonl` with the content
hash of what it read. Run the layers by hand and nothing records it; there is no second path
that produces the corpus.

The runners are loose scripts rather than installed commands
([claim-graphs#26](https://github.com/zmainen/claim-graphs/issues/26)), so they need the
machinery on `PYTHONPATH` and the graph named explicitly. `make env` prints that environment
from the one place that defines it:

```bash
eval "$(make env)"          # CLAIM_GRAPHS, CLAIM_GRAPHS_ROOT, CLAIM_GRAPHS_CORPUS_DIR, PYTHONPATH
CG=$CLAIM_GRAPHS

# induce a claim tree, running whatever it still needs first
python3 $CG/scripts/pipeline.py run gadeke-2026-guilt-insula claim-tree

# what would that do? — the commands, in dependency order, running none of them
python3 $CG/scripts/pipeline.py run gadeke-2026-guilt-insula claim-tree --dry-run

# what does the paper assert that no claim accounts for? (no model calls)
python3 $CG/scripts/pipeline.py run gadeke-2026-guilt-insula coverage

# record that a person read a version and approved it
python3 $CG/scripts/pipeline.py approve gadeke-2026-guilt-insula claim-tree --by "your name"

# where every paper stands against every layer
python3 $CG/scripts/pipeline.py state

# export every paper to MIRA JSON-LD, with a gap report per paper
python3 $CG/scripts/export_mira.py --all
```

The commands a dry run prints are relative to the machinery checkout, which is where they run;
the graph they read and write reaches them as `CLAIM_GRAPHS_ROOT`.

`mappings/` holds the adjudicated coverage verdicts per paper. The mechanical match answers
"does a claim restate this statistic or name this panel", which is a proxy for the question
that matters and wrong in both directions; the residue is judged once and stored, so it can
be audited rather than silently recomputed. For Gädeke: 245 spans, 78 carrying a result, 64
accounted for, 15 asserting nothing, 14 real gaps, nothing unexamined.

`exports/` holds the result for every paper: a strict `.mira.jsonld`, an
`.mira-extended.jsonld` carrying what MIRA has no vocabulary for, and a `.gap-report.md`
saying exactly what the strict file dropped. The export is byte-stable, so regenerating it
and diffing is a real check. What each standard can and cannot represent is documented in
[`docs/schema-mapping/`](docs/schema-mapping/README.md).

## Running the site locally

```bash
cd site
npm install
npm run dev          # eLife papers only (public)
npm run dev:all      # all papers including private lab papers
```

`build-data.js` reads the layer declaration from the machinery, so these need the sibling
checkout too — set `CLAIM_GRAPHS` if it is somewhere else. `make data` from the root does this
for you and runs the Python generators the site's data depends on; `npm run dev` alone rebuilds
only what JavaScript can.

### Sharing a review build

To produce a portable static build (no dev environment needed to view):

```bash
cd site
npm run build:share
# dist/ is now a self-contained static site
# Zip and send, or serve locally:
cd dist
python3 -m http.server 8000
# Open http://localhost:8000
```

See `site/SHARE-README.md` for reviewer instructions.

## Collaboration

- Zach Mainen — Mainen Lab, Champalimaud Research, Lisbon
- Tim Behrens — Oxford
- Damian Pattinson, Andy Collings — eLife

## Related work

- Shadow Scientific Ecosystem paper (preprint forthcoming) — the theoretical argument for open, adversarial, panel-level claim infrastructure
- [Library Theorem (arXiv:2603.21272)](https://arxiv.org/abs/2603.21272) — formal grounding for the claim graph structure
- Leo Pucter's group — complementary open approach at finer claim granularity
