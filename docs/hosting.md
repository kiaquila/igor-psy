# Hosting operations

## Yandex Object Storage

- Cloud: `cloud-boreas-538`; folder: `default` (`b1g2uqor8icma0k4tbkv`).
- Bucket: `igor-psy.ks-design.art`, standard storage, maximum size 1 GB.
- Website index: `index.html`; error document: `404.html`.
- Object reads are public. Bucket listing and settings require authentication.
- Website endpoint: `http://igor-psy.ks-design.art.website.yandexcloud.net`.
- HTTPS certificate: `igor-psy-https` (`fpqsir26gsi5kqgt2cq3`), managed by Certificate Manager.
- Keep the DNS-only CNAME `_acme-challenge.igor-psy` → `fpqsir26gsi5kqgt2cq3.cm.yandexcloud.net` for certificate renewal.
- The production DNS-only CNAME `igor-psy` points to `igor-psy.ks-design.art.website.yandexcloud.net`. Cloudflare provides DNS; no Yandex Cloud DNS zone or CDN is needed.

## GitHub publication

The `Production Deploy` workflow accepts only successful Project CI push runs from this repository's `main`. It resolves the latest eligible revision after entering the production concurrency group and rechecks `main` before uploading.

The GitHub `production` environment needs two secrets:

- `YC_STORAGE_ACCESS_KEY_ID`
- `YC_STORAGE_SECRET_ACCESS_KEY`

The dedicated service account is `igor-psy-github-deploy` (`ajemc2jstud256u2ph58`). It has `storage.uploader` assigned directly on this bucket and no cloud or folder roles. IAM or ACL permission is required in addition to the bucket policy; a policy alone does not grant upload access. See the [Object Storage access checks](https://yandex.cloud/en/docs/storage/security/overview). Bucket policy `igor-psy-deploy`, rule `GitHubPublish`, allows only `s3:PutObject`, `s3:GetObject`, `s3:DeleteObject`, and `s3:ListBucket` for this account on `igor-psy.ks-design.art` and its objects (`igor-psy.ks-design.art/*`). The key is stored only in the two GitHub production environment secrets above; the environment permits `main` only. Do not grant folder-wide `editor`, `admin`, or `storage.admin` access. The effective permissions allow listing, reading, publishing, and overwriting objects in this public website bucket. The uploader role does not permit object deletion or bucket configuration, even though the policy includes `s3:DeleteObject`; the workflow retains old objects. The key cannot control other cloud resources.

The Ubuntu runner's AWS CLI uploads assets before HTML with `Cache-Control: no-cache`. Publication is not atomic across objects. Old objects are retained to make rollback easier; remove obsolete objects deliberately after checking references. Do not store private files in `public/` or this bucket.

Smoke checks compare `/`, `/practice/`, CSS, the portrait, and a missing route against the published revision, including a real HTTP 404.

## Recovery

To restore a previous version, check out a known-good revision and upload its `public/` files to the same bucket, assets first and HTML last. Re-run the production smoke checks. A normal successful CI push on `main` publishes the current `main` again.

The former Cloudflare Worker and `wrangler.json` are retained during migration. Restoring that hosting requires restoring its custom-domain binding in Cloudflare as well as its deployment workflow. Do not change DNS records for other sites in `ks-design.art`.

## Costs

The bucket's 1 GB limit constrains stored data, not traffic or charges. Monitor Object Storage outgoing traffic and operation counts in Yandex Billing. The active `igor-psy-monthly-100-rub` notification alerts the billing account owner at 50 and 100 RUB of monthly consumption after discounts, across all services and clouds in that billing account. It expires on 2030-12-31. This is an alert, not a spending cap. Review current [Object Storage tariffs](https://yandex.cloud/ru/docs/storage/pricing) before changing services or estimating a larger campaign.
