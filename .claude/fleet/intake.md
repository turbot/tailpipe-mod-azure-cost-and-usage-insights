# Direction: turbot/tailpipe-mod-azure-cost-and-usage-insights

## What this product is
A Powerpipe mod, listed on the Powerpipe hub, with dashboards for Azure cost and usage data that Tailpipe collects with its Azure plugin.
- Promised today: the overview dashboard, the cost by resource group, service, subscription and tag dashboards, and the `database` variable.
- Each dashboard is built from SQL queries over Tailpipe's `azure_cost_and_usage_actual` table.
- A fault: a dashboard that an earlier release or the docs promise does not load, fails, or shows a wrong number for the cost data it reads. A feature: a new dashboard, panel or variable, however it is worded.
- This repo's code: the mod's `.pp` files, its docs and images, and its CI. The `azure_cost_and_usage_actual` table and its columns are in turbot/tailpipe-plugin-azure; Powerpipe and Tailpipe are elsewhere.

## Principles
- A number on a dashboard matches the cost data it comes from: a filter or a join never drops a cost or counts it twice.
- The mod works with the released Powerpipe, Tailpipe and Azure plugin, never only with a development build.
- Names stay stable: a user's saved command, or link to a dashboard, keeps working.

## Not what we're building
- Data collection, or a change to the table's columns: that is the Azure plugin.
- Alerts, schedules or notifications: Powerpipe and Flowpipe do that.

## Patches we don't want
- A renamed dashboard or variable that an owner did not ask for.

## Areas
dashboards, variables, docs, CI

## Running issues
- **Adding or removing a dashboard or a variable waits for an owner.** The mod has no benchmarks, so its dashboards are
  its top level: today `cost_and_usage_actual_overview_dashboard`,
  `cost_and_usage_actual_cost_by_resource_group_dashboard`, `cost_and_usage_actual_cost_by_service_dashboard`,
  `cost_and_usage_actual_cost_by_subscription_dashboard` and `cost_and_usage_actual_cost_by_tag_dashboard`. A variable
  is a `variable` block, today only `database`. It waits whoever raised the issue, and an owner's go, or taking the hold
  off, lets it run as written. A panel added to, changed in or removed from an existing dashboard passes.
- **Model.** Choose Opus for a new panel or a change to how a number is worked out. Choose Sonnet for the rest: docs, titles, a fix with a clear cause, and CI.
