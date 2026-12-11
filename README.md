# corvin.sydow.ch

Source of https://corvin.sydow.ch.

## Structure

- home/ is the main page, published at / as it is (and not a submodule).
- rhone2024/ is the Jekyll blog of the 2024 Rhone tour, published at /rhone2024/.
- paris2026/ is the Jekyll blog of the 2026 Paris exchange, published at /paris2026/.
- m1-room-changes/ is the Sorbonne Physics M1 room change calendar, published at /m1-room-changes/.

Submodule conventions:
Each has a build.sh that takes the base URL and an output directory.
Its "# apt:" line lists the packages it needs.

## Local development
After cloning/moving to a different directory:
```bash
git submodule update --init # checkout submodule source
bash install-submodule-git-hooks.sh # Hardwire the hook that automatically bumbs *and pushes* parent when a submodule is commited
```

To build locally, install the packages listed in the build.sh files, then run:

```bash
bash build.sh
python3 -m http.server -d _site # serve locally
```
On every push to main, .github/workflows/ci.yml runs the same build.sh and deploys
_site to GitHub Pages. Sites that did not change since the last build are skipped.
