# DeliveriesResponse

## Example Usage

```typescript
import { DeliveriesResponse } from "@formance/formance-sdk/sdk/models/webhooks";

let value: DeliveriesResponse = {
  cursor: {
    data: [
      {
        attemptCount: 628748,
        configID: "06747bcf-7f5e-47d6-b164-fc36fac4ae83",
        createdAt: new Date("2025-12-21T19:07:43.897Z"),
        eventID: "<id>",
        eventType: "<value>",
        id: "cfefc239-3c57-4022-b609-a3f3da688944",
        replayGeneration: 227893,
        status: "succeeded",
        updatedAt: new Date("2025-09-16T23:16:56.096Z"),
      },
    ],
    hasMore: false,
  },
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `cursor`                                                                                      | [webhooks.DeliveriesResponseCursor](../../../sdk/models/webhooks/deliveriesresponsecursor.md) | :heavy_check_mark:                                                                            | Paginated cursor wrapping the list of deliveries                                              |