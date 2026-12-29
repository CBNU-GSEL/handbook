# Contributing

This repository is public. Review the following before opening a pull
request.

## Language

Write in US English. `pixi run docs-check` runs Vale and typos to catch
spelling and common style issues; fix anything it flags before requesting
review.

## Page purpose

Each page should have a clear, single purpose that matches its place in the
navigation (see `zensical.toml`). Prefer short, focused pages over long
pages that mix several topics. If a page grows unfocused, split it.

## Public-safe content

This repository is public. Do not add:

- Private repository content, or links to private repositories.
- Internal or non-public URLs.
- Node names, hostnames, IP addresses, or other hardware/infrastructure
  identifiers.
- Kubernetes topology, cluster layout, or other operational detail.
- Operator-only instructions or credentials.

If a page needs to reference internal systems, describe the concept at a
level safe for a public audience and point readers to the appropriate
internal or private documentation instead of duplicating it here.

## Style

- Do not include editor comments such as "TODO" or "fix me" in published
  pages.
- Keep formatting close to Zensical defaults; avoid custom CSS, JavaScript,
  or animation.

## Diagrams

Use [Mermaid](https://zensical.org/docs/authoring/diagrams/) for diagrams
instead of images; Mermaid diagrams stay text-diffable.

## Commits and pull requests

- Format every commit subject as `type(scope): <gitmoji> <subject>` (72
  characters or fewer, using an official Unicode emoji from
  [gitmoji.dev](https://gitmoji.dev/)).
- Use Conventional Commits for pull request titles (gitmoji is optional in
  pull request titles).
- Use a GitHub no-reply commit email
  (`<id>+<login>@users.noreply.github.com`) for both author and committer.
- Do not include automated AI or model attribution footers or unsolicited
  `Co-authored-by` trailers in commit messages, pull request titles, or pull
  request bodies.

## Before opening a pull request

```bash
pixi install --locked
pixi run docs-check
```

`docs-check` must pass locally before requesting review; the same checks
run in CI on every pull request.
