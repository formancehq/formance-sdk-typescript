# Workflow

A workflow definition and the stages it runs

## Example Usage

```typescript
import { Workflow } from "@formance/formance-sdk/sdk/models/orchestration";

let value: Workflow = {
  config: {
    stages: [],
  },
  createdAt: new Date("2026-01-05T03:38:52.460Z"),
  id: "<id>",
  updatedAt: new Date("2025-02-13T09:17:54.479Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `config`                                                                                      | [orchestration.WorkflowConfig](../../../sdk/models/orchestration/workflowconfig.md)           | :heavy_check_mark:                                                                            | The stages a workflow runs, in order                                                          |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the workflow was created                                                                 |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | Unique identifier of the workflow                                                             |
| `updatedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the workflow was last modified                                                           |