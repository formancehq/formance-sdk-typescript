# GetWorkflowInstanceResponse

## Example Usage

```typescript
import { GetWorkflowInstanceResponse } from "@formance/formance-sdk/sdk/models/orchestration";

let value: GetWorkflowInstanceResponse = {
  data: {
    createdAt: new Date("2026-08-22T22:26:43.331Z"),
    id: "<id>",
    terminated: false,
    updatedAt: new Date("2025-07-15T21:27:20.126Z"),
    workflowID: "<id>",
  },
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `data`                                                                                  | [orchestration.WorkflowInstance](../../../sdk/models/orchestration/workflowinstance.md) | :heavy_check_mark:                                                                      | One run of a workflow, tracking its per-stage progress                                  |