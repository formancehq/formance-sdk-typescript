# V3ConnectorScheduleInstancesCursorResponse

## Example Usage

```typescript
import { V3ConnectorScheduleInstancesCursorResponse } from "@formance/formance-sdk/sdk/models/payments";

let value: V3ConnectorScheduleInstancesCursorResponse = {
  cursor: {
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
  },
};
```

## Fields

| Field                                                                                                                                         | Type                                                                                                                                          | Required                                                                                                                                      | Description                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `cursor`                                                                                                                                      | [payments.V3ConnectorScheduleInstancesCursorResponseCursor](../../../sdk/models/payments/v3connectorscheduleinstancescursorresponsecursor.md) | :heavy_check_mark:                                                                                                                            | Paginated cursor wrapping the schedule's runs                                                                                                 |