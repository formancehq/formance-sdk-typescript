# TransferInitiationsCursor

OK

## Example Usage

```typescript
import { TransferInitiationsCursor } from "@formance/formance-sdk/sdk/models/payments";

let value: TransferInitiationsCursor = {
  cursor: {
    data: [
      {
        amount: 746822n,
        asset: "USD",
        connectorID: "<id>",
        createdAt: new Date("2027-08-19T04:54:44.387Z"),
        description: "acidly silky psst consequently burgeon",
        destinationAccountID: "<id>",
        id: "XXX",
        initialAmount: 318776n,
        provider: "<value>",
        reference: "<value>",
        scheduledAt: new Date("2027-02-25T13:45:10.514Z"),
        sourceAccountID: "<id>",
        status: "FAILED",
        type: "PAYOUT",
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

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `cursor`                                                                                                    | [payments.TransferInitiationsCursorCursor](../../../sdk/models/payments/transferinitiationscursorcursor.md) | :heavy_check_mark:                                                                                          | Paginated cursor wrapping the list of transfer initiations                                                  |