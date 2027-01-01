# Regex lints

Regex lints are custom regular expression based rules for linting different languages and files. The goal is to simplify development in languages without proper LSP servers and linters. Our linting rules cannot match full-fledged linters with proper file parsing enabled. The goal of this project is to provide some level of IDE-like features understanding pros and cons beforehand. Despite the fact proper linters are less likely to make mistakes implementing them sometimes can be overkill.

## Installation

> Questions:
> - [What to install to be able to apply these linting rules?](https://github.com/Emilanchiki-industries/Recommendations/blob/main/README.md#error-detection)

To make use of our linting rules install extensions from above and then copy just those objects under `dryerLint.ruleSets` which are related to the languages you work with (check `dryerLint.ruleSets.[{index}].language` property). Paste copied objects to your `.vscode/settings.json` file.

## Demonstration

> Questions:
> - [What to install to match our style of errors / warnings?](https://github.com/Emilanchiki-industries/Recommendations/tree/main#error-highlighting)

This is how usage of our linting rules looks like with extensions from above preinstalled:

![Batch file linting](./Batch%20file%20linting.png)
