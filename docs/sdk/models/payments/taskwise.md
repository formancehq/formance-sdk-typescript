# TaskWise

## Example Usage

```typescript
import { TaskWise } from "@formance/formance-sdk/sdk/models/payments";

let value: TaskWise = {
  connectorID: "<id>",
  createdAt: new Date("2026-10-15T19:48:44.290Z"),
  descriptor: {},
  id: "24a5d2b6-06be-4ce5-98c8-dd49a985ef0e",
  status: "TERMINATED",
  updatedAt: new Date("2025-09-11T19:17:03.871Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `connectorID`                                                                                 | *string*                                                                                      | :heavy_check_mark:                                                                            | Identifier of the connector the task runs against                                             |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the task was created                                                                     |
| `descriptor`                                                                                  | [payments.TaskWiseDescriptor](../../../sdk/models/payments/taskwisedescriptor.md)             | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `error`                                                                                       | *string*                                                                                      | :heavy_minus_sign:                                                                            | Why the task failed, absent when it succeeded                                                 |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | Unique identifier of the task                                                                 |
| `state`                                                                                       | [payments.TaskWiseState](../../../sdk/models/payments/taskwisestate.md)                       | :heavy_minus_sign:                                                                            | Internal progress state the task resumes from                                                 |
| `status`                                                                                      | [payments.TaskStatus](../../../sdk/models/payments/taskstatus.md)                             | :heavy_check_mark:                                                                            | Where a task stands, from pending or active through to stopped, terminated or failed          |
| `updatedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the task was last updated                                                                |