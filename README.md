# CodeRabbit organization configuration

This repository provides the central CodeRabbit configuration for repositories
in the `cpaikr` GitHub organization. Repositories without a local
`.coderabbit.yaml` use the defaults in [`.coderabbit.yaml`](./.coderabbit.yaml).

## Customize a repository

To override selected settings while retaining the organization defaults, add a
`.coderabbit.yaml` at the root of the individual repository with
`inheritance: true`:

```yaml
# yaml-language-server: $schema=https://coderabbit.ai/integrations/schema.v2.json

inheritance: true

reviews:
  path_instructions:
    - path: "src/api/**"
      instructions: "Ensure backward compatibility."
```

Inheritance is disabled by default. If a repository adds `.coderabbit.yaml`
without `inheritance: true`, its configuration stops the inheritance chain and
does not merge with this central file.

When inheritance is enabled:

- Repository scalar values override central values.
- Nested objects are merged.
- Arrays keep repository items first, followed by unique central items.

## Review workflow

Skip the `coderabbit-review` label on routine PRs. For high-risk changes or
an explicit review request, add the label once the PR is ready. The
[`chill` profile](https://docs.coderabbit.ai/pr-reviews/review-style) allows
critical, major and minor findings inline. CodeRabbit may collapse lower
priority comments on large reviews.

Opening a PR or pushing more commits does not trigger a review by default.
To request another pass explicitly, comment `@coderabbitai review`.

### Who can trigger a review

- Applying `coderabbit-review` requires Triage, Write, Maintain, or Admin access
  to the repository. Ordinary external contributors cannot apply it.
- An outside collaborator with Triage or higher access can apply the label and
  trigger a review even though they are not an organization member.
- Comment interactions such as `@coderabbitai review` are restricted to
  `cpaikr` organization members by `chat.allow_non_org_members: false`.
- The comment restriction does not affect label-triggered reviews.

To inspect the effective configuration and the source of each value, comment
the following on a pull request:

```text
@coderabbitai configuration
```

## Dashboard settings

Inheritance applies at every configuration level. This central file currently
does not set `inheritance: true`, so ordinary repository and organization UI
settings below it are not merged into the effective configuration. CodeRabbit
global overrides remain higher priority and still apply.

If organization UI settings should fill values omitted by the central file, add
`inheritance: true` to this repository's `.coderabbit.yaml` as well.

## Documentation

- [Central configuration](https://docs.coderabbit.ai/configuration/central-configuration)
- [Configuration inheritance](https://docs.coderabbit.ai/configuration/configuration-inheritance)
- [Configuration reference](https://docs.coderabbit.ai/reference/configuration)
