# PUP Link Checker

[![GitHub Action](https://img.shields.io/badge/GitHub-Action-2088FF?logo=githubactions)](./action.yml)
[![Release](https://img.shields.io/github/v/release/pup-pack/link-checker?logo=github)](https://github.com/pup-pack/link-checker/releases)
[![Repo](https://img.shields.io/badge/repo-GitHub-black?logo=github)](https://github.com/pup-pack/link-checker)
[![MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](./LICENSE)

> Opinionated link checking powered by Lychee

Part of the PUP Pack (Professional Upkeep of Projects).

## Purpose

Professional projects should provide reliable links to supporting
documentation, resources, and references.

Automated link checking can encounter transient network failures,
rate limits, and websites that reject automated requests.

PUP Link Checker combines the Lychee GitHub Action with an opinionated,
maintained configuration developed through practical repository upkeep.

- Check links in Markdown, HTML, and YAML files.
- Reduce false failures with retries, timeouts, and exclusions.
- Use shared defaults without maintaining a configuration in every repository.
- Preserve repository-specific Lychee configurations when provided.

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

Each run adds a summary to the workflow run page in the **Actions** tab.

When every link works, the summary shows 0 errors and the run passes:

![Example summary table with all links passing: 25 links in total, 21 successful, 4 excluded, and 0 errors](./images/summary_all_good.png)

When a link is broken, the run fails.
The summary lists each broken link with its file, line, and reason:

![Example summary table with errors: 24 links in total, 18 successful, 4 excluded, and 2 errors, followed by the two broken links in CHANGELOG.md](./images/summary.png)

The example with errors was run before the first release,
so two links in the changelog did not exist yet.

## Use Your Own Configuration

To use different settings, add `.github/lychee.toml` to your repository.
It replaces the default configuration; the two are not combined.

Start from the
[default configuration](https://github.com/pup-pack/link-checker/blob/main/.github/lychee.toml),
and see the
[Lychee documentation](https://lychee.cli.rs/) for all options.

## Limitations

Some websites block automated tools,
even when their pages work in a browser.
When a site refuses the check,
the link checker cannot tell whether the link works.

By default, these links pass, so that working links are not reported as broken.
This means a broken link on one of these sites may be missed.
Check important links by hand.

These are the responses "403 Forbidden" and "429 Too Many Requests".
To report them as errors, remove `403` and `429` from `accept`
in your repository's `.github/lychee.toml`.

## See Also

- [Lychee link checker](https://lychee.cli.rs/)
- [lychee-action](https://github.com/lycheeverse/lychee-action)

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
