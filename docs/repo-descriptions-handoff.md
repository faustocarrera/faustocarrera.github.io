# Handoff: repository descriptions and topics

Updates the description and topics of 8 public repositories.

**Status:** not run yet.

## Before you start

- Install the [GitHub CLI](https://cli.github.com).
- Log in with an account that has admin access to the repositories: `gh auth login`.

## Commands

`--description` replaces the current text. `--add-topic` keeps the existing topics.

```bash
gh repo edit faustocarrera/ai-usage \
  --description "Token usage and cost reports for Claude Code, Gemini CLI and Antigravity. Pure Python, no dependencies." \
  --add-topic claude-code,gemini-cli,token-usage,cli

gh repo edit faustocarrera/ai-agent-kit \
  --description "Claude Code plugin with skills to calibrate skills, refactor CLAUDE.md, explore repos and write plain English." \
  --add-topic claude-code,claude-code-plugin,ai-agents

gh repo edit faustocarrera/garmin-compare-data \
  --description "Compare workouts from FIT files in your browser: heart rate, pace, cadence and power. No login, no uploads." \
  --add-topic garmin,fit-files,react,typescript

gh repo edit faustocarrera/table-extractor \
  --description "Chrome and Firefox extension that extracts HTML tables from any page as JSON." \
  --add-topic chrome-extension,firefox-addon,json

gh repo edit faustocarrera/json-converter \
  --description "Convert JSON files to CSV, XML or SQL from the command line." \
  --add-topic json,csv,sql,cli

gh repo edit faustocarrera/color-palette-extractor \
  --description "Extract the dominant colors of an image as hex, JSON and PNG swatches." \
  --add-topic color-palette,image-processing,python

gh repo edit faustocarrera/qr-generator \
  --description "Generate and decode QR codes from the command line, with custom colors, size and error correction." \
  --add-topic cli

gh repo edit faustocarrera/weather-cli \
  --description "Current, hourly and daily weather in your terminal, powered by Pirate Weather." \
  --add-topic weather,cli,python
```

## Check the result

```bash
gh repo list faustocarrera --visibility public --no-archived --source \
  --json name,description,repositoryTopics
```

## Not included

`imgur-python`, `pysmoke`, `imgur-python-docs` and `Action-Script` are archived, so they are read-only until unarchived.
