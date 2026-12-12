# blog/

Draft article: **Understanding Gemara: Exploring Machine-Readable Governance Through a Contributor's Perspective** (`gemara-contributor-journey.md`).

Purpose: a beginner-friendly, technically checked introduction to Gemara written from a newcomer contributor's point of view. It is a personal draft. It is **not** an official project document, has not been reviewed by maintainers, and has not been published, committed or proposed as a PR.

Files:

- `gemara-contributor-journey.md`: the article (contains the Mermaid diagram inline).
- `architecture.mmd`: the same diagram as a standalone file.
- `README.md`: this note.

Alternative title if you want one: *Gemara from the inside: learning machine-readable governance as a new contributor*.

## Where each claim comes from (so you can defend it)

| Claim in the article | Source to open | How I checked |
|---|---|---|
| Seven layers, names, "definitions produce documents, measurements produce logs", Layer 4 has no artifact, model closed under ADR-0008 | <https://gemara.openssf.org/model/> (`04-the-model`, `05.x`, `07.x` pages) | Read the pages |
| Artifact → layer mapping | `schema-nav.yml` in `gemaraproj/website` | Read the file (`layer:` values) |
| Schema status stable vs experimental | `@gemara(status="...")` in line 4 of each `*.cue` | `grep -n '@gemara(status' *.cue` |
| `#ControlCatalog` rules (unique ids, group check, applicability check) | `controlcatalog.cue` | Read; excerpt is abridged |
| `#ArtifactType` enum, `MappingDocument`/`Lexicon` exist | `metadata.cue`, `mappingdocument.cue`, `lexicon.cue` | Read |
| Threat needs `capabilities`; control has optional `threats`/`guidelines`; policy imports and risks; evaluation/enforcement/audit relationships | `threatcatalog.cue`, `controlcatalog.cue`, `policy.cue`, `evaluationlog.cue`, `enforcementlog.cue`, `auditlog.cue` | Read the field definitions |
| Valid and invalid walkthrough results | `release-controls.yaml` (my illustration, in the article) | Ran `cue vet -c -d '#ControlCatalog'` against the local checkout **and** `github.com/gemaraproj/gemara@v1.6.0` with cue v0.15.1: valid exits 0, typo'd group gives `_groupValidation."1"` |
| `"banana"` version and `Be good.` requirement text pass | same | Ran both through `cue vet`: exit 0 |
| Misspelled field rejected | same | `controls.0.objectiv: field not allowed` |
| `gemara.Load` does not run CUE validation and ignores unknown fields | go-gemara `loaders.go`, `internal/codec/codec.go` | Read the code, then ran a short Go program (`gemara.Load[gemara.ControlCatalog]`) on the dangling-group and misspelled-field files: both loaded with no error |
| Go types are generated from CUE | `generated_types.go` header | Read |
| MCP tools/resources/prompts | `gemara-mcp` README | Read; **I did not run the server** |
| Release versions (v1.6.0, v0.13.0, v0.6.0) | `gh release list` for each repo | Ran it on 10–11 Dec 2026 |
| Contribution statuses (#684, #702, #710 merged; #721 open) | GitHub | `gh pr view` / `gh issue view` |

To re-run the checks yourself: install cue (`go install cuelang.org/go/cmd/cue@v0.15.1`), save the YAML from the article, and run the two `cue vet` commands. Swap one group id to see the error.

## Claims I could not fully verify

- **Mermaid rendering.** I wrote the diagram carefully but did not render it. Paste it into <https://mermaid.live> or GitHub preview before publishing.
- **Python and React SDKs.** The article only says they exist (website and org repo list). I did not inspect them.
- **gemara-mcp behaviour.** Described from its README only.
- **go-gemara has no validator.** I searched for validation functions with `grep` and found none that runs the schema. A maintainer may know of one I missed, or a planned one. Soften or confirm before publishing.
- **My "why separate definitions from measurements" paragraph** is my own reasoning, labelled as such in the article.
- **Edge labels in the diagram** ("referenced by", "tests conformance with", and so on) paraphrase the model pages and the schema comments; the model page's own figure is richer.
- **The FAQ claim that you don't need to write CUE** is quoted from the website, not tested.
- **Fixtures "most of the time one broken rule":** `fixtures.yaml` says a few older ones break more than one.

## Things to investigate personally before publishing

1. **`go-gemara` README says the CUE module is `gemara@v0`** while the schemas repo and the tutorial use `@v1`/`v1.6.0`. Confirm whether that is intentional before you phrase it as a question in the article.
2. **Does any go-gemara or gemara-mcp path validate on load** (for example in `bundle`, or a newer unreleased commit)? Ask in `#gemara` or check the latest `main`.
3. **The repo `VERSION` file says `v0.17.0-dev`** while releases are `v1.x`. I did not use it, but you may be asked.
4. **`https://gemara.openssf.org/specifications/`** (your listed URL) is now just a redirect stub to `/roadmap.html`. I did not cite it. Check whether a replacement "tool specifications" page exists.
5. **Read the website how-to guides** (write a control catalog, policy, risk catalog, OSCAL export) so you can say whether a runnable cross-layer example already exists. The DX section currently phrases this as a question.
6. **#721**: the article states it as reported and open and says it was investigated with an AI assistant. Re-run the reproduction yourself before leaning on it in discussion.
7. **Re-check statuses and versions** on the day you publish; several schemas are experimental and may change.
8. Have a maintainer glance at the "What could make the developer experience better?" section. It is phrased as observations, but tone matters.

## Housekeeping

The `blog/` directory is untracked in this repository checkout (branch `chore/dependabot-track-go-modules`). Nothing was committed or pushed. Take care not to include it in an unrelated commit; if you want it out of `git status`, move it outside the repo or add it to `.git/info/exclude`.
