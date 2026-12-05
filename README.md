# Landing Page for Psychologist Igor Cherkasov

A single-page website for Igor Cherkasov’s private psychology practice. The Sage palette pairs muted green with pale green accents on a white background.

## Local preview

```sh
python3 -m http.server 8789 --bind 127.0.0.1 --directory public
```

Open `http://127.0.0.1:8789/`.

## Development

Run `sh scripts/preflight.sh` before opening a pull request. See the [development guide](docs/development.md) for the review process.

## Hosting

The production site is hosted in Yandex Object Storage at https://igor-psy.ks-design.art.
GitHub Actions publishes the latest `main` revision after its push passes Project CI, then compares production pages and assets with that revision.
See [hosting operations](docs/hosting.md) for access, cost controls, and recovery.

`wrangler.json` remains available for the former Cloudflare deployment and local route validation.
