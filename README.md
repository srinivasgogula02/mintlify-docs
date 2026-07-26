# Jobing AI documentation

This repository contains the customer documentation for Jobing AI. The content is written for people who may not know how MCP, form endpoints, or web publishing work.

## Development

Install the Mintlify CLI:

```bash
npm i -g mint
```

Preview the docs:

```bash
mint dev
```

Validate changes before publishing:

```bash
mint broken-links
mint a11y
mint validate
```

Mintlify publishes changes after they are pushed to the connected default branch.
