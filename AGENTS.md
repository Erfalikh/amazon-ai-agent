# Amazon AI Agent

## Project objective

Build a modular platform for Amazon product research, supplier intelligence,
profitability analysis, and opportunity ranking.

## Development standards

- Use n8n and JavaScript for workflow development.
- Before creating a workflow, review the exports in `workflows/` and use the
  n8n MCP connection to inspect existing workflows.
- When workflow names are duplicated, identify each workflow by its ID.
- Reuse existing components whenever practical.
- Preserve existing naming conventions and data schemas.

## Safety and financial controls

- Never classify simulated financial data as verified.
- Never automatically purchase products.
- Keep production writes and autonomous purchasing disabled until explicitly approved.
- Obtain approval before activating workflows, consuming paid API credits,
  or modifying production data.
- Run database write tests only in approved sandbox tables.

## Testing standards

- Test successful scenarios, missing data, and failure scenarios.
- Verify duplicate prevention and data integrity.
- Never report unexecuted tests as passed. Identify any tests that were skipped.

## GitHub standards

- Review changes before committing.
- Never commit credentials, API keys, or access tokens.
- Request and receive approval before committing or pushing changes.

## Documentation standards

- Prepare a daily summary for Notion covering changes, tests, decisions,
  costs, and unresolved issues.
- Treat the three existing backlog items as the current register. Check them
  before adding an entry and update matching items to avoid duplicates.
