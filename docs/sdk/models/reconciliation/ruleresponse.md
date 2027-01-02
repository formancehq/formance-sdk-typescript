# RuleResponse

OK

## Example Usage

```typescript
import { RuleResponse } from "@formance/formance-sdk/sdk/models/reconciliation";

let value: RuleResponse = {
  data: {
    createdAt: new Date("2027-05-04T20:51:33.717Z"),
    enabled: true,
    id: "eeb0f296-7394-4121-938f-af3ad156db81",
    name: "<value>",
    schedule: {
      expr: "*/15 * * * *",
      kind: "cron",
      safetyMargin: "30s",
      tz: "UTC",
    },
    severity: "high",
    templateKind: "ledger_vs_pool_drift",
    templateSpec: {},
    updatedAt: new Date("2027-12-23T01:46:47.048Z"),
  },
};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `data`                                                                  | [reconciliation.Rule](../../../sdk/models/reconciliation/rule.md)       | :heavy_check_mark:                                                      | A monitoring rule evaluated on a schedule, raising alerts when it fails |