# Greyfoot B1 Reach — cross-connector probe 003

- Date: 2026-11-22 (America/Denver)
- Token: `GF-B1MIX-20261122-C9D4`
- Source: ChatGPT connector reach test
- Location: GitHub sandbox branch `gf-connector-permission-test-20261122`
- Scope: non-sensitive test metadata only; no passwords, personal mail, transcripts, or credentials

## Objective

Prove that the GitHub connector can write an ordinary Markdown file to a pre-existing sandbox branch, fetch it back without modification, and pass an exact cross-connector token to a Cloudmind document and private Notion page.

## Execution boundaries

- Only this test branch, never `main`
- No releases, PRs, merges, external sends, or automation
- Every subsequent stage should independently retrieve and preserve the token
- A successful file relay is not continuous context/memory transfer or full blind benchmark completion

## Receipt status

GitHub write: pending independent readback at file creation.
Other app stages: pending until independently verified.
