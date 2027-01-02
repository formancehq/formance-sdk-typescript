# CreateTriggerResponse

## Example Usage

```typescript
import { CreateTriggerResponse } from "@formance/formance-sdk/sdk/models/orchestration";

let value: CreateTriggerResponse = {
  data: {
    createdAt: new Date("2027-01-16T02:05:41.379Z"),
    event: "<value>",
    id: "<id>",
    workflowID: "<id>",
  },
};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `data`                                                                | [orchestration.Trigger](../../../sdk/models/orchestration/trigger.md) | :heavy_check_mark:                                                    | A rule that starts a workflow when a matching event arrives           |