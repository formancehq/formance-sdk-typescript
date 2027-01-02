# V3GetTaskResponse

## Example Usage

```typescript
import { V3GetTaskResponse } from "@formance/formance-sdk/sdk/models/payments";

let value: V3GetTaskResponse = {
  data: {
    createdAt: new Date("2026-01-18T05:15:34.750Z"),
    id: "<id>",
    status: "PROCESSING",
    updatedAt: new Date("2027-04-03T10:27:10.324Z"),
  },
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `data`                                                                               | [payments.V3Task](../../../sdk/models/payments/v3task.md)                            | :heavy_check_mark:                                                                   | An asynchronous unit of work, tracking an operation that completes in the background |