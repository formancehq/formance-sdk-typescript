# V2RunWorkflowResponse

## Example Usage

```typescript
import { V2RunWorkflowResponse } from "@formance/formance-sdk/sdk/models/orchestration";

let value: V2RunWorkflowResponse = {
  data: {
    createdAt: new Date("2025-11-04T08:33:43.354Z"),
    id: "<id>",
    terminated: false,
    updatedAt: new Date("2026-03-21T21:29:44.141Z"),
    workflowID: "<id>",
  },
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `data`                                                                                      | [orchestration.V2WorkflowInstance](../../../sdk/models/orchestration/v2workflowinstance.md) | :heavy_check_mark:                                                                          | One run of a workflow, tracking its per-stage progress                                      |