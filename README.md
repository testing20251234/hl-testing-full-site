# HL testing full site

Internal **team-review** copy of the House Longevity website (home + pricing + AEO guides).
Static HTML, hosted on GitHub Pages for review only.

- **Not for public launch.** Every page carries `noindex, nofollow` + `robots.txt Disallow: /` so search/AI engines do not index this testing copy.
- **Pricing** reflects `project-pricing/bedrock-pricing.md` (live bedrock) at build time. **Buy buttons are placeholders** (`href="#"`, `data-pkg=...`) pending the Stripe link list.
- **Images** are hotlinked from Wix as SBH placeholders — self-host before any real launch.
- **AEO guides** were compliance-revised (SG: HCSA/MASA/CPFTA/ASAS/HSA) on 2026-06-15; the "Best Recovery Methods" pillar is intentionally excluded pending a rewrite.

**Source of truth** (build script + guide sources, not in this repo):
`claude-code-test/project-hl-website/build.py` + `claude-code-test/project-hl-aeo/`.
Regenerate with `python3 build.py`, then copy the output here.
