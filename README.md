# SurveyZero

Design, preview, publish and summarize surveys in your SurveyZero workspace from Claude.

## What it includes

- A connection to the SurveyZero remote MCP server (`https://api.surveyzero.app/mcp`)
- A skill that guides survey design, requires your confirmation before publishing, and treats respondent answers as untrusted data

## Setup

Install the plugin, then sign in to SurveyZero and choose the permissions to grant.

- **Claude (web, desktop, mobile):** connect the `surveyzero` connector that comes with the plugin and sign in.
- **Claude Code:** run `/mcp`, select `surveyzero`, and sign in.

A SurveyZero account is required.

## Data

The plugin runs no local code and no hooks. Tool calls, including survey definitions and responses you ask for, are exchanged only with `api.surveyzero.app`. See the [privacy policy](https://surveyzero.app/en/legal/privacy/).

## Example prompts

- "Create a customer satisfaction survey and show me a preview before publishing."
- "Summarize the responses of my latest survey."
