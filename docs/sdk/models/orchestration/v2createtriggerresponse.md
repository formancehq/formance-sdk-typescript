# V2CreateTriggerResponse

## Example Usage

```typescript
import { V2CreateTriggerResponse } from "@formance/formance-sdk/sdk/models/orchestration";

let value: V2CreateTriggerResponse = {
  data: {
    createdAt: new Date("2025-05-07T15:20:44.177Z"),
    event: "<value>",
    id: "<id>",
    workflowID: "<id>",
  },
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `data`                                                                    | [orchestration.V2Trigger](../../../sdk/models/orchestration/v2trigger.md) | :heavy_check_mark:                                                        | A rule that starts a workflow when a matching event arrives               |