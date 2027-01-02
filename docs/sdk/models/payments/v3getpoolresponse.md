# V3GetPoolResponse

## Example Usage

```typescript
import { V3GetPoolResponse } from "@formance/formance-sdk/sdk/models/payments";

let value: V3GetPoolResponse = {
  data: {
    createdAt: new Date("2025-12-23T04:42:17.268Z"),
    id: "<id>",
    name: "<value>",
    poolAccounts: [
      "<value 1>",
    ],
  },
};
```

## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `data`                                                           | [payments.V3Pool](../../../sdk/models/payments/v3pool.md)        | :heavy_check_mark:                                               | A named group of accounts whose balances are aggregated together |