Welcome to the Vultron wiki!


# Markdown Style Guide

- use asterisks for `*emphasis*` &rarr; *emphasis*
- use asterisks for `**strong**` &rarr; **strong**

## Markdown Lint

Markdownlint-cli2 will be run against pull requests to main, so get in the habit of using it.

```shell
$ markdownlint-cli2 --config .markdownlint-cli2.yaml --fix "**/*.md" "#node_modules"
```

**Hint:** You can set this up to run in your IDE automatically if you want to save time.


The config file rules are explained in the [markdownlint-cli2 documentation](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md).
