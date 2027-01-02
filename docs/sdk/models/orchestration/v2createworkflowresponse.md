# V2CreateWorkflowResponse

## Example Usage

```typescript
import { V2CreateWorkflowResponse } from "@formance/formance-sdk/sdk/models/orchestration";

let value: V2CreateWorkflowResponse = {
  data: {
    config: {
      stages: [
        {
          "key": "<value>",
        },
        {},
      ],
    },
    createdAt: new Date("2026-12-15T12:44:33.497Z"),
    id: "<id>",
    updatedAt: new Date("2026-02-07T19:25:48.478Z"),
  },
};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `data`                                                                      | [orchestration.V2Workflow](../../../sdk/models/orchestration/v2workflow.md) | :heavy_check_mark:                                                          | A workflow definition and the stages it runs                                |