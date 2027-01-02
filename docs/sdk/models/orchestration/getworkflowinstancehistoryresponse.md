# GetWorkflowInstanceHistoryResponse

## Example Usage

```typescript
import { GetWorkflowInstanceHistoryResponse } from "@formance/formance-sdk/sdk/models/orchestration";

let value: GetWorkflowInstanceHistoryResponse = {
  data: [
    {
      input: {
        event: "<value>",
      },
      name: "<value>",
      startedAt: new Date("2026-10-07T13:27:58.907Z"),
      terminated: false,
    },
  ],
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `data`                                                                                                  | [orchestration.WorkflowInstanceHistory](../../../sdk/models/orchestration/workflowinstancehistory.md)[] | :heavy_check_mark:                                                                                      | Per-stage history of a workflow run                                                                     |