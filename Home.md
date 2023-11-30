Welcome to the Vultron wiki!


# Markdown Style Guide

Markdown gives you more options, but these are for consistency:

- use asterisks for `*emphasis*` &rarr; *emphasis*
- use asterisks for `**strong**` &rarr; **strong**
- use dashes for `- bullets`


## Markdown Lint

Markdownlint-cli2 will be run against pull requests to main, so it's good to get in the habit of using it.

```shell
$ markdownlint-cli2 --config .markdownlint-cli2.yaml --fix "**/*.md" "#node_modules"
```

The config file rules are explained in the [markdownlint-cli2 documentation](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md).
