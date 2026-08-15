# Cost Guardrails

## Project limit

- Maximum total project cost: A$10
- Azure working threshold: A$2
- Stop work and investigate when the threshold is reached.

## Azure controls

- Dedicated resource group
- Cost budget alerts at 50%, 80%, and 100%
- No always-on compute
- No Mapping Data Flows, VMs, Databricks, Batch, or other unapproved compute
- Manual pipeline triggers during development

> Azure pay-as-you-go budgets generate alerts; they are not hard spending caps.

## Snowflake controls

- Trial active: TODO
- Free balance available: TODO
- Cloud: TODO
- General region: TODO
- Payment method attached: TODO
- X-Small warehouse with 60-second auto-suspend

## AI controls

- GitHub Models free usage only during development
- Paid GitHub Models usage disabled
- OpenAI API purchase deferred

## Cleanup

TODO: Record the planned deletion date and final cleanup checklist.
