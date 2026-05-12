# RFCs and Community Proposals

Request for Comments documents for MobilityDB ecosystem proposals. Each RFC has a GitHub Discussion for community sign-off and a branch in the main repository containing the full proposal document.

## RFC document structure

An RFC document under `doc/rfc/<name>/README.md` describes the AS-IS state of the proposal:

1. The Problem: what is broken or missing in the current ecosystem.
2. Proposal: what the change does, with the API, format, or specification stated as a current fact.
3. Related: links to the Discussion thread and the implementation PR.

Sections that describe development history (Why Now, Alternatives Considered, Open Questions) are not part of the document; discussion of those happens in the linked GitHub Discussion and remains there.

## RFC process

1. Author opens a branch `rfc/<name>` and adds `doc/rfc/<name>/README.md`.
2. Author opens a GitHub Discussion (category: Ideas) linking to the branch.
3. Community comments on the Discussion; the document is revised in-branch.
4. Maintainers close the Discussion with an outcome (accepted, deferred, or withdrawn).

Cross-project RFCs (for example a change that requires an upstream project to accept a patch) first gather MobilityDB community context via a Discussion here, then the author files a PR against the upstream project citing the Discussion.
