# ShipBlu Developer Docs

This repo contains the public documentation for the ShipBlu last-mile delivery API, published at
[docs.shipblu.com](https://docs.shipblu.com).
It is for merchants who have a ShipBlu account (or want one) and would like to connect their online
store to our delivery service.

## What's in the docs

| Page | File | URL |
|:-----|:-----|:----|
| Home | `docs/_docs/01_index.md` | `/` |
| Create Your Account | `docs/_docs/02_create_account.md` | `/create-account` |
| Quick Start | `docs/_docs/03_quick_start.md` | `/quick-start` |
| API Basics | `docs/_docs/04_api_basics.md` | `/api-basics` |
| Tutorial | `docs/_docs/05_tutorial.md` | `/tutorial` |
| Order Statuses | `docs/_docs/06_statuses.md` | `/statuses` |
| Webhooks | `docs/_docs/07_webhooks.md` | `/webhooks` |
| API Reference | `docs/_docs/08_api_reference.md` | `/api-reference` |
| Merchant App Guide | `docs/_docs/09_merchant_app.md` | `/merchant-app` |
| myBlu | `docs/_docs/10_myblu.md` | `/myblu` |
| About | `docs/_docs/about.md` | `/about/` |
| Privacy Policy | `docs/_docs/privacy_policy.md` | `/privacy-policy/` |

Other files:

- `docs/_config.yml`: site settings, navigation and the **shared links** (see below)
- `docs/assets/js/ShipBluAPI.json`: the Postman collection linked from the docs
- `docs/assets/img/`: images used in the pages

## Editing the docs

The site is built with [Jekyll](https://jekyllrb.com) and the
[Just the Docs](https://just-the-docs.com) theme. Every page is a Markdown file in `docs/_docs/`.

- **Menu order** comes from `nav_order` in each page's front matter, not from the file name.
- **Page URL** comes from `permalink`.
- **"Last modified" date**: update `last_modified_date` when you change a page.
- **Callouts**: put `{: .note }`, `{: .tip }`, `{: .important }` or `{: .warning }` on the line
  before a `> quote` block.
- **Buttons**: `[Text](url){: .btn .btn-primary }`.

### Shared links

URLs used on many pages are defined once in `docs/_config.yml` and used as `{{ site.<name> }}`:

| Name | Current value |
|:-----|:--------------|
| `signup_url` | `https://merchant.staging.shipblu.com/en/sign-up` |
| `production_signup_url` | `https://business.shipblu.com/en/sign-up` |
| `sandbox_app_url` | `https://merchant.staging.shipblu.com` |
| `production_app_url` | `https://business.shipblu.com` |
| `sandbox_api_url` | `https://api.staging.shipblu.com/api/v1` |
| `production_api_url` | `https://api.shipblu.com/api/v1` |
| `swagger_url` | `https://api.staging.shipblu.com/docs/` |
| `support_url` | `https://support.shipblu.com/en/support/solutions` |

To change the sandbox sign-up link everywhere, edit `signup_url`. The **Sign up** link in the header
(under `aux_links`, which can't use variables) points to production, so keep it in step with
`production_signup_url`. Restart `jekyll serve` after editing `_config.yml`.

### Keeping the docs accurate

The docs describe two other ShipBlu codebases. When they change, check these pages:

| When this changes... | Check |
|:---------------------|:------|
| Order, tracking, label, pricing or webhook endpoints in `backbone-api` | Tutorial, API Basics, Order Statuses, Webhooks, API Reference, Postman collection |
| Sign-up, Settings → Integrations, label preferences or any other merchant app page | Create Your Account, Quick Start, Webhooks, Home, Merchant App Guide |

## Running the site locally

You need Ruby 3.x and Bundler.

```bash
cd docs
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>.

## Contributing

1. Create a branch from `main`.
2. Edit the Markdown files and preview them locally.
3. Open a pull request. The site is published from `main`.

Found a mistake but can't fix it yourself? [Open an issue](https://github.com/ShipBlu/shipblu.github.io/issues/new/choose).

## License

See [LICENSE](LICENSE) file.
