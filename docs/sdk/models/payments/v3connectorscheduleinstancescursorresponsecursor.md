# V3ConnectorScheduleInstancesCursorResponseCursor

Paginated cursor wrapping the schedule's runs

## Example Usage

```typescript
import { V3ConnectorScheduleInstancesCursorResponseCursor } from "@formance/formance-sdk/sdk/models/payments";

let value: V3ConnectorScheduleInstancesCursorResponseCursor = {
  data: [
    {
      connectorID: "<value>",
      createdAt: new Date("2026-01-22T07:33:19.567Z"),
      id: "<id>",
      scheduleID: "<id>",
      terminated: false,
      updatedAt: new Date("2027-03-29T07:17:50.946Z"),
    },
  ],
  hasMore: false,
  next: "",
  pageSize: 15,
  previous: "YXVsdCBhbmQgYSBtYXhpbXVtIG1heF9yZXN1bHRzLol=",
};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `data`                                                              | [payments.V3Instance](../../../sdk/models/payments/v3instance.md)[] | :heavy_check_mark:                                                  | N/A                                                                 |                                                                     |
| `hasMore`                                                           | *boolean*                                                           | :heavy_check_mark:                                                  | N/A                                                                 | false                                                               |
| `next`                                                              | *string*                                                            | :heavy_minus_sign:                                                  | N/A                                                                 |                                                                     |
| `pageSize`                                                          | *number*                                                            | :heavy_check_mark:                                                  | N/A                                                                 | 15                                                                  |
| `previous`                                                          | *string*                                                            | :heavy_minus_sign:                                                  | N/A                                                                 | YXVsdCBhbmQgYSBtYXhpbXVtIG1heF9yZXN1bHRzLol=                        |