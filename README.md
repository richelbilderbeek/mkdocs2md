# mkdocs2md

<!-- markdownlint-disable MD013 --><!-- Badges cannot be split up over lines, hence will break 80 characters per line -->

[![R-CMD-check](https://github.com/richelbilderbeek/mkdocs2md/actions/workflows/R-CMD-check.yaml/badge.svg?branch=main)](https://github.com/richelbilderbeek/mkdocs2md/actions/workflows/R-CMD-check.yaml)
[![codecov.io](https://codecov.io/github/richelbilderbeek/mkdocs2md/coverage.svg?branch=main)](https://codecov.io/github/richelbilderbeek/mkdocs2md/branch/main)

<!-- markdownlint-enable MD013 -->

R package to convert MkDocs markdown to regular markdown

## Installation

```bash
install.packages("remotes")
remotes::install_github("richelbilderbeek/mkdocs2md")
```

## Usage

```r
mkdocs2md::convert_file_to_markdown("mkdocs_file.md", "markdown_file.md")
```
