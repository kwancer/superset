---
name: testing-view-as-table
description: Test the dashboard "View as Table" feature that displays chart data in table format. Use when verifying metric label display, column display names, or the useDatasetDrillInfo hook.
---

# Testing: Dashboard "View as Table" Feature

## Overview
The "View as Table" feature in dashboards displays chart query results in a table. Column headers come from `columnDisplayNames` which is derived from `verbose_map` (built by `useDatasetDrillInfo` hook).

## Key Files
- `superset-frontend/src/hooks/apiResources/datasets.ts` — `createVerboseMap`, `addFormDataMetricLabelsToVerboseMap`, `useDatasetDrillInfo`
- `superset-frontend/src/hooks/apiResources/datasets.test.ts` — Unit tests
- `superset-frontend/src/dashboard/components/SliceHeaderControls/index.tsx` — Passes `columnDisplayNames` to table pane
- `superset-frontend/src/explore/components/DataTablesPane/components/useGridResultTable.tsx` — Uses `columnDisplayNames` for header labels

## Running Unit Tests
```bash
cd superset-frontend
npx cross-env NODE_ENV=test jest --testPathPatterns='src/hooks/apiResources/datasets.test.ts' --no-coverage
```

## What the Tests Cover
- `createVerboseMap`: Maps dataset columns/metrics to verbose names
- `addFormDataMetricLabelsToVerboseMap`: Merges custom metric labels from chart formData into verbose_map
- `useDatasetDrillInfo`: Hook that fetches drill info and builds verbose_map (with formData metric labels)

## E2E Testing Notes
- Full E2E testing requires a running Superset instance with:
  - A configured database with data
  - A chart (e.g., Pie chart) with a custom metric label
  - A dashboard containing that chart
- Docker-compose builds from source (slow). Consider using pre-built images if available.
- The bug scenario: Create Pie chart → Edit metric label → Add to dashboard → Click "View as Table" → Check column header shows custom label, not "undefined"

## Data Flow
1. `SliceHeaderControls` calls `useDatasetDrillInfo(datasetId, dashboardId, formData)`
2. Hook fetches `/api/v1/dataset/{id}/drill_info/` (returns only dimension columns, NOT metrics)
3. `createVerboseMap` builds map from dataset columns/metrics
4. `addFormDataMetricLabelsToVerboseMap` merges custom metric labels from formData
5. `verbose_map` is passed as `columnDisplayNames` to `ResultsPaneOnDashboard`
6. `useGridColumns` uses `columnDisplayNames[key] ?? key` for header labels

## Common Issues
- The `drill_info` endpoint does NOT return metrics (only columns with `groupby=True`)
- Custom metric labels live in `formData.metric`, `formData.metrics`, `formData.metric_2`, or `formData.percent_metrics`
- If metric labels aren't appearing, check that `addFormDataMetricLabelsToVerboseMap` is being called with the correct formData

## Devin Secrets Needed
None required for unit testing. Full E2E testing would need Superset login credentials.
