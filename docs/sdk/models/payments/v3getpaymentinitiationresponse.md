# V3GetPaymentInitiationResponse

## Example Usage

```typescript
import { V3GetPaymentInitiationResponse } from "@formance/formance-sdk/sdk/models/payments";

let value: V3GetPaymentInitiationResponse = {
  data: {
    amount: 582036n,
    asset: "<value>",
    connectorID: "<value>",
    createdAt: new Date("2025-03-24T08:19:56.502Z"),
    description: "vaguely row hello",
    id: "<id>",
    provider: "<value>",
    reference: "<value>",
    scheduledAt: new Date("2027-02-05T13:54:27.030Z"),
    status: "REVERSE_FAILED",
    type: "PAYOUT",
  },
};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `data`                                                                              | [payments.V3PaymentInitiation](../../../sdk/models/payments/v3paymentinitiation.md) | :heavy_check_mark:                                                                  | A payment Formance asked a connector to execute                                     |