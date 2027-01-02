# V2Workflow

A workflow definition and the stages it runs

## Example Usage

```typescript
import { V2Workflow } from "@formance/formance-sdk/sdk/models/orchestration";

let value: V2Workflow = {
  config: {
    stages: [
      {
        "key": "<value>",
      },
      {},
    ],
  },
  createdAt: new Date("2027-03-29T06:03:44.782Z"),
  id: "<id>",
  updatedAt: new Date("2026-02-04T19:43:55.899Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `config`                                                                                      | [orchestration.V2WorkflowConfig](../../../sdk/models/orchestration/v2workflowconfig.md)       | :heavy_check_mark:                                                                            | The stages a workflow runs, in order                                                          |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the workflow was created                                                                 |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | Unique identifier of the workflow                                                             |
| `updatedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the workflow was last modified                                                           |