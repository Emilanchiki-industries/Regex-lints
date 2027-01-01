# Regex lints

Here you can find our custom regular expression based rules for linting different languages. The goal is to simplify development in languages without proper LSP servers and linters.

## Installation

> Prerequisites:
> - **extensions**: [Dryer Lint extension](https://marketplace.visualstudio.com/items?itemName=pwintz.dryer-lint) (pre-release version)

To make use of our linting rules install extensions from above and then copy just those objects under `dryerLint.ruleSets` which are related to the languages you work with (check `dryerLint.ruleSets.[{index}].language` property). Paste copied objects to your `.vscode/settings.json` file.

## Demonstration

This is how usage of our linting rules looks like:

![Batch file linting](./Batch%20file%20linting.png)

To display errors and warnings inline we utilize these extensions:

- [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens): to put lint text inline
- [Error Boxxy](https://marketplace.visualstudio.com/items?itemName=Roman.error-boxxy): to replace squiggly lines with text outlines
