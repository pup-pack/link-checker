# PUP Link Checker

[![Marketplace](https://img.shields.io/badge/Marketplace-PUP%20Link%20Checker-2088FF?logo=githubactions)](https://github.com/marketplace/actions/pup-link-checker)
[![GitHub Action](https://img.shields.io/badge/GitHub-Action-2088FF?logo=githubactions)](./action.yml)
[![Release](https://img.shields.io/github/v/release/pup-pack/link-checker?logo=github)](https://github.com/pup-pack/link-checker/releases)
[![Repo](https://img.shields.io/badge/repo-GitHub-black?logo=github)](https://github.com/pup-pack/link-checker)
[![MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](./LICENSE)

> Opinionated link checking powered by Lychee

Part of the PUP Pack (Professional Upkeep of Projects).

## Purpose

Project documentation helps readers find the information and resources
they need to understand, use, and contribute to a project.
Links connect readers to instructions, examples, related projects,
references, and other resources.

Over time, files are renamed, pages move, and websites disappear.
A link that worked when it was added may stop working even when
nothing in the project has changed.

Rather than checking each link manually,
a **link checker** attempts to
reach each destination and reports links it could not verify.
Running link checks automatically through GitHub Actions helps
maintainers identify problems.

Yet, not every failed check indicates a broken link.
Websites may be temporarily unavailable, slow to respond,
or configured to block automated requests.

The **PUP Link Checker** combines the
**Lychee GitHub Action** with an
opinionated, maintained configuration
developed through practical repository upkeep.

The PUP Link Checker:

- Checks links in Markdown, HTML, and YAML files.
- Reduces false failures with retries, timeouts, and exclusions.
- Uses shared defaults without maintaining a configuration in every repository.
- Preserves repository-specific Lychee configurations when provided.

## Check Links in a Repository

Create `.github/workflows/links.yml`:

```yaml
name: Check Links

on:
  pull_request:
  schedule:
    - cron: "0 6 1 * *"
  workflow_dispatch:

permissions:
  contents: read

jobs:
  links:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Check links
        uses: pup-pack/link-checker@v0.1.0
```

The action checks out the repository,
so no separate checkout step is needed.
Because it does a fresh checkout,
files created by earlier steps in the same job
may be removed.
Run it in its own job.

For stronger supply-chain security,
pin the action to a full commit SHA.

## Read the Results

Each run adds a **summary** table to the
workflow run page in the **Actions** tab.

When every link works,
the summary shows 0 errors and the run passes:

![Example summary table with all links passing: 25 links in total, 21 successful, 4 excluded, and 0 errors](./images/summary_all_good.png)

When a link is broken, the run fails.
The summary lists each broken link with its file, line, and reason:

![Example summary table with errors: 24 links in total, 18 successful, 4 excluded, and 2 errors, followed by the two broken links in CHANGELOG.md](./images/summary.png)

The example with errors was run before the first release,
so two links in the changelog did not yet exist.

## Use Your Own Configuration

To use different settings, add `.github/lychee.toml` to your repository.
Your file will replace the default configuration;
the two are not combined.

Start from the
[default configuration](https://github.com/pup-pack/link-checker/blob/main/.github/lychee.toml),
and see the
[Lychee documentation](https://lychee.cli.rs/) for all options.

## Limitations

Some websites block automated tools from checking a link.
Their pages may work in a browser,
but if the site refuses automated checks,
the tool cannot determine if the link works (or not).

By default, our configuration passes blocked links
rather than reporting them broken.
This means a broken link may not be flagged;
please check important links by hand.

Our configuration accepts blocking responses
including "403 Forbidden" and "429 Too Many Requests".
To report them as errors instead, remove `403` and `429` from `accept`
in your repository's `.github/lychee.toml`.

## See Also

- [Lychee link checker](https://lychee.cli.rs/)
- [lychee-action](https://github.com/lycheeverse/lychee-action)

## Action

[GitHub Action](https://github.com/marketplace/actions/pup-link-checker)

## Annotations

[annotations.md](./.annotations/annotations.md)

## Changelog

[CHANGELOG.md](./CHANGELOG.md)

## Citation

[CITATION.cff](./CITATION.cff)

## License

[MIT](./LICENSE)

## PUP Pack

This GitHub Action is part of the
[Professional Upkeep of Projects (PUP) tools](https://github.com/pup-pack).
