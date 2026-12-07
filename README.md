# grapharch-ghpages

[![Check](https://github.com/EKGF/grapharch-ghpages/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/EKGF/grapharch-ghpages/actions/workflows/check.yml)
[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-grapharch--ghpages-2563eb?logo=github)](https://github.com/marketplace/actions/grapharch-ghpages)
[![GraphArch](https://img.shields.io/badge/GraphArch-2563eb)](https://ekgf.github.io/grapharch/)
[![License](https://img.shields.io/github/license/EKGF/grapharch-ghpages)](LICENSE)

Build documentation from your ontologies, shapes, Markdown and other RDF with
[GraphArch](https://github.com/EKGF/grapharch) and publish it to GitHub Pages
in one step.

Every run installs the latest published GraphArch release and verifies its
checksum and source provenance, so scheduled runs pick up generator
improvements without a commit in your repository.

## Usage

In your repository settings, set **Pages → Build and deployment → Source** to
**GitHub Actions**. Then add a workflow:

```yaml
name: Documentation
on:
  push:
    branches: [main]
  schedule:
    - cron: '17 5 * * 1'
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: false
jobs:
  documentation:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.docs.outputs.page-url }}
    steps:
      - uses: actions/checkout@v7
      - uses: EKGF/grapharch-ghpages@v0
        id: docs
```

GraphArch finds the project and target from the publication hints in your
repository's RDF. To use separate publication definitions, set `definitions`,
`project` and `target` together.

The action deploys only on a push, scheduled or manual run of the default
branch of a public repository. Other runs, such as pull requests, build the
site and upload the Pages artifact without deploying. Set `deploy: false` to
never deploy.

## Inputs

| Input | Default | Description |
|---|---|---|
| `source` | `.` | Directory containing the documentation sources |
| `source-kind` | `checkout` | `checkout` records Git provenance from the local checkout; `directory` collects a plain directory |
| `definitions` | | External publication definitions, with `project` and `target` |
| `project` | | Project IRI in `definitions` |
| `target` | | Target IRI in `definitions` |
| `edition` | derived | Edition for PDF targets: `default` on the default branch, `pr-<number>` for pull requests, the version for `v*` tags, otherwise the branch slug |
| `output` | `build/docs` | Output root directory |
| `include-kg` | `true` | Publish the documentation knowledge graph as `documentation.nq` |
| `deploy` | `true` | `false` uploads the Pages artifact without deploying |
| `uml-renderer` | `true` | Install Java and PlantUML for authored PlantUML diagrams; set `false` when your sources contain none |
| `java-home` | | Preinstalled Java runtime to use instead of Temurin 21 |

OWL class neighborhood diagrams need no Java or PlantUML: GraphArch draws
them with the native Rust renderer from
[owl-uml-class-diagram](https://github.com/EKGF/owl-uml-class-diagram). Java and
PlantUML are only for diagrams you author in PlantUML. See
[OWL class diagrams](https://ekgf.github.io/grapharch/features/owl-class-diagrams/).

## Outputs

| Output | Description |
|---|---|
| `page-url` | GitHub Pages URL; empty when the run did not deploy |
| `publication-path` | Absolute path of the generated website |
| `pdf-path` | Absolute path of the collection PDF; empty when there is none |
| `kg-path` | Absolute path of the documentation knowledge graph archive |
| `version` | GraphArch version used for the build |
| `revision` | Source commit of that GraphArch release |

## Versions

`v0` moves to each new release of this action automatically. Pin an exact tag such as
`v0.0.1` to freeze the action itself; the GraphArch generator it installs is
always the latest verified release.

## More

- [GitHub Actions guide](https://ekgf.github.io/grapharch/usage/github-actions/):
  building without deploying, reusable workflows, and runners without network
  access to Temurin downloads.
- [Getting started](https://ekgf.github.io/grapharch/usage/getting-started/):
  install GraphArch locally and build the same site on your machine.

## License

[MIT](LICENSE)
