# CreateWorkflowResponse

## Example Usage

```typescript
import { CreateWorkflowResponse } from "@formance/formance-sdk/sdk/models/orchestration";

let value: CreateWorkflowResponse = {
  data: {
    config: {
      stages: [],
    },
    createdAt: new Date("2027-08-13T20:40:15.713Z"),
    id: "<id>",
    updatedAt: new Date("2026-06-19T11:43:54.013Z"),
  },
};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `data`                                                                  | [orchestration.Workflow](../../../sdk/models/orchestration/workflow.md) | :heavy_check_mark:                                                      | A workflow definition and the stages it runs                            |