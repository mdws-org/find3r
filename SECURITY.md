# Security policy

## Reporting a vulnerability

Report a vulnerability privately through GitHub: open the Security tab of this repository and choose "Report a vulnerability" (https://github.com/mdws-org/find3r/security/advisories/new). Do not open a public issue for a security problem.

A report must name the URL or file, the steps that show the problem, and what an attacker gains.

## Scope

In scope: this fork as served at https://find3r.thebenmeadows.com/ (Cloudflare Pages, with the response headers in `_headers` and the rewrites in `_redirects`), and the files in this repository, including `agent/`, `gateway/` and `tools/`.

Out of scope: the original find3r at https://find3r.app/ (report problems there to its author), the published apps and artworks that the site opens, the public JSON-RPC endpoints it reads, and the onchain contracts.

The site has no backend and no accounts, and it never asks for a wallet connection or a signature.

## Checks that run in CI

- `.github/workflows/scorecard.yml`: OpenSSF Scorecard, weekly and on every push to `main`, with results published to the Scorecard API and uploaded to code scanning.
- Dependabot (`.github/dependabot.yml`): weekly update pull requests for the npm dependency in `tools/tests/` and for the GitHub Actions in the workflows, each held until the release is 7 days old.
- CodeQL code scanning, configured in the repository settings.

The browser checks in `tools/tests/` (content-security policy, touch sizes, ENS names, reading measure) are run by hand before a change ships. They do not run in CI.

## Known, accepted risks

None is recorded. The repository has no lockfile for a dependency scanner to read: the only manifest is `tools/tests/package.json`, a development tool run by hand. The site's JavaScript files are prebuilt bundles from upstream find3r with their dependencies inlined, which no scanner in CI checks. `THIRD_PARTY_NOTICES.txt` and the license comments at the end of each bundle name them.
