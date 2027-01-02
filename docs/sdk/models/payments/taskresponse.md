# TaskResponse

OK

## Example Usage

```typescript
import { TaskResponse } from "@formance/formance-sdk/sdk/models/payments";

let value: TaskResponse = {
  data: {
    connectorID: "<id>",
    createdAt: new Date("2026-03-18T15:42:13.378Z"),
    descriptor: {},
    id: "843d5b9c-ce89-4155-98c9-f5db2d82a9a3",
    status: "STOPPED",
    updatedAt: new Date("2027-08-30T15:47:44.478Z"),
  },
};
```

## Fields

| Field                       | Type                        | Required                    | Description                 |
| --------------------------- | --------------------------- | --------------------------- | --------------------------- |
| `data`                      | *payments.TaskResponseData* | :heavy_check_mark:          | The requested task          |