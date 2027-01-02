# AlertsCursorResponseCursor

Paginated cursor wrapping the list of alerts

## Example Usage

```typescript
import { AlertsCursorResponseCursor } from "@formance/formance-sdk/sdk/models/reconciliation";

let value: AlertsCursorResponseCursor = {
  data: [
    {
      ack: {
        at: new Date("2025-08-14T14:32:43.016Z"),
        by: "ops@buildr.com",
      },
      createdAt: new Date("2025-01-01T12:54:32.442Z"),
      fingerprint: "asset:USD/2",
      firstSeenAt: new Date("2025-01-20T18:59:36.161Z"),
      id: "a154f8a9-9bcb-463e-ad4c-d7a89674ec3a",
      lastEvaluationID: "49c6a128-3999-40d7-80ec-1e4adf945b73",
      lastSeenAt: new Date("2025-11-11T08:53:15.128Z"),
      occurrenceCount: 122249,
      periodID: "2026-03",
      ruleID: "9a793457-df0a-4f67-ad38-b7ab9ecbee52",
      severity: "info",
      snooze: {
        at: new Date("2025-06-05T03:09:18.644Z"),
        by: "ops@buildr.com",
        until: new Date("2027-05-02T17:02:33.529Z"),
      },
      status: "ACKNOWLEDGED",
      updatedAt: new Date("2027-09-07T22:34:41.309Z"),
    },
  ],
  hasMore: true,
  pageSize: 292747,
};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `data`                                                                | [reconciliation.Alert](../../../sdk/models/reconciliation/alert.md)[] | :heavy_check_mark:                                                    | N/A                                                                   |
| `hasMore`                                                             | *boolean*                                                             | :heavy_check_mark:                                                    | N/A                                                                   |
| `next`                                                                | *string*                                                              | :heavy_minus_sign:                                                    | N/A                                                                   |
| `pageSize`                                                            | *number*                                                              | :heavy_check_mark:                                                    | N/A                                                                   |
| `previous`                                                            | *string*                                                              | :heavy_minus_sign:                                                    | N/A                                                                   |