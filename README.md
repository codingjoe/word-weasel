# Word Weasel

**Flag vague words in PR titles, descriptions, and docs.**

Word Weasel is a GitHub Action that checks text against a wordlist of vague or ambiguous terms. It fails when a listed term appears and reports the term as a GitHub annotation.

## Usage

```yaml
# .github/workflows/pull-rqeuest.yml
# Flag vague words in PR titles and descriptions
name: "Word Weasel"
on:
  pull_request:
    types:
      - opened
      - edited
      - reopened
      # Optional, if you want to include the check in branch protection rules
      # - synchronize
jobs:
  pr-title:
    name: "PR Title"
    runs-on: ubuntu-latest
    timeout-minutes: 1
    if: ${{ github.actor != 'dependabot[bot]' }}
    steps:
      - uses: codingjoe/word-weasel@v1
        with:
          text: ${{ github.event.pull_request.title }}
  pr-body:
    name: "PR Body"
    runs-on: ubuntu-latest
    timeout-minutes: 1
    if: ${{ github.actor != 'dependabot[bot]' }}
    steps:
      - uses: codingjoe/word-weasel@v1
        with:
          text: ${{ github.event.pull_request.body }}
```

### Ignore words

GitHub Actions inputs are strings. To ignore words, put each word on a new line:

```yaml
      - uses: codingjoe/word-weasel@v1
        with:
          text: ${{ github.event.pull_request.title }}
          ignore: |
            clean
            proper
```

You can also separate words with commas or spaces.
