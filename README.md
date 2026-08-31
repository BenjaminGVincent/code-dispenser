# Code Dispenser

A single-page app, hostable on GitHub Pages, that dispenses unique 7-letter
error-correcting codes from `example_codes_length_7.fasta`. When a user requests
a code, the app marks that record's FASTA header as used (with a timestamp and
the requester's name) by committing the updated file back to this repository via
the GitHub API. Marked codes are never dispensed again.

The codes are codewords of a [7,5,3] shortened Hamming code over GF(27)
(alphabet A–Z plus "7", though only all-letter codewords are included), so any
two codes differ in at least 3 positions and any single-character error in a
code is correctable.

## Files

- `index.html` — the app (no build step, no dependencies)
- `example_codes_length_7.fasta` — 10,000 codes; headers gain
  ` used=<ISO timestamp> by=<name>` as codes are dispensed

## Setup

1. **Create a GitHub repository** (e.g. `code-dispenser`) and push these files
   to its root on the `main` branch.

2. **Enable GitHub Pages**: repo → Settings → Pages → Source: "Deploy from a
   branch" → branch `main`, folder `/ (root)`. The app will be at
   `https://<user>.github.io/<repo>/`.

3. **Create an access token** (each user needs one, or share one within a
   trusted group): GitHub → Settings → Developer settings → Personal access
   tokens → Fine-grained tokens → Generate new token.
   - Repository access: **Only select repositories** → this repo
   - Permissions: **Contents → Read and write** (nothing else)

4. **Open the app**, expand *Settings*, and fill in owner, repo, branch, file
   path, and the token. These are stored in the browser's localStorage only and
   sent only to `api.github.com`. Owner and repo are pre-filled automatically
   when served from a `*.github.io` URL.

## Usage

Enter your name (optional), choose how many codes you need (1–100), and click
**Get codes**. Batch requests are claimed atomically in a single commit and can
be copied to the clipboard or downloaded as a small FASTA file. The app:

1. fetches the current FASTA and its git blob SHA,
2. finds the first record without ` used=` in its header,
3. commits the file back with that header marked
   (`>code_000042 used=2026-08-31T20:15:00.000Z by=bvincent`),
4. shows you the code.

Concurrent users are safe: the commit is conditional on the blob SHA, so if two
people claim at the same instant, one commit is rejected with a conflict and
that client automatically re-fetches and claims the next free code.

## Notes

- The FASTA file stays a valid FASTA file throughout; `used=` metadata lives in
  the header lines, so downstream tools can still read the sequences.
- To audit dispensed codes: `grep ' used=' example_codes_length_7.fasta`.
- To add more codes later, append records to the FASTA (the full 1M-code file
  exists in the parent project); the app picks up new records automatically.
- Do **not** commit a token to the repo or embed it in `index.html` — GitHub
  revokes exposed tokens automatically, and the page is public.
