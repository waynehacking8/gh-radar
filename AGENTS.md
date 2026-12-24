# gh-radar

Daily email digest of trending GitHub tools. README.md has the scoring, the settings and the layout.

- Test: `python3 -m unittest discover -s tests -t .` (Python 3.12)
- `.github/workflows/radar.yml` runs every day, mails the digest and commits `digests/` and `state/`. Pull before you push, and do not edit those two folders by hand.
- `job-radar-state/` belongs to job-radar, which is archived.
- This repository is public: no secret and no private address in it.
