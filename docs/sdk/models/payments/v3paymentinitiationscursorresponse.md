# V3PaymentInitiationsCursorResponse

## Example Usage

```typescript
import { V3PaymentInitiationsCursorResponse } from "@formance/formance-sdk/sdk/models/payments";

let value: V3PaymentInitiationsCursorResponse = {
  cursor: {
    data: [
      {
        amount: 625271n,
        asset: "<value>",
        connectorID: "<value>",
        createdAt: new Date("2025-05-19T13:33:36.621Z"),
        description: "damaged futon tuba",
        id: "<id>",
        provider: "<value>",
        reference: "<value>",
        scheduledAt: new Date("2025-07-29T03:07:59.062Z"),
        status: "REVERSE_PROCESSING",
        type: "UNKNOWN",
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
| `cursor`                                                                                                                      | [payments.V3PaymentInitiationsCursorResponseCursor](../../../sdk/models/payments/v3paymentinitiationscursorresponsecursor.md) | :heavy_check_mark:                                                                                                            | Paginated cursor wrapping the list of payment initiations                                                                     |