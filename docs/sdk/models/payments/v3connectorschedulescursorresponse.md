# V3ConnectorSchedulesCursorResponse

## Example Usage

```typescript
import { V3ConnectorSchedulesCursorResponse } from "@formance/formance-sdk/sdk/models/payments";

let value: V3ConnectorSchedulesCursorResponse = {
  cursor: {
    data: [
      {
        connectorID: "<value>",
        createdAt: new Date("2025-06-08T16:12:12.910Z"),
        id: "<id>",
      },
    ],
    hasMore: false,
    next: "",
    pageSize: 15,
    previous: "YXVsdCBhbmQgYSBtYXhpbXVtIG1heF9yZXN1bHRzLol=",
  },
};
```

## Fields

| Field                                                                                                                         | Type                                                                                                                          | Required                                                                                                                      | Description                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `cursor`                                                                                                                      | [payments.V3ConnectorSchedulesCursorResponseCursor](../../../sdk/models/payments/v3connectorschedulescursorresponsecursor.md) | :heavy_check_mark:                                                                                                            | Paginated cursor wrapping the connector's schedules                                                                           |