# V3BalancesCursorResponseCursor

Paginated cursor wrapping the list of balances

## Example Usage

```typescript
import { V3BalancesCursorResponseCursor } from "@formance/formance-sdk/sdk/models/payments";

let value: V3BalancesCursorResponseCursor = {
  data: [
    {
      accountID: "<id>",
      asset: "<value>",
      balance: 369013n,
      createdAt: new Date("2026-01-07T16:54:30.612Z"),
      lastUpdatedAt: new Date("2026-11-04T14:44:03.418Z"),
    },
  ],
  hasMore: false,
  next: "",
  pageSize: 15,
  previous: "YXVsdCBhbmQgYSBtYXhpbXVtIG1heF9yZXN1bHRzLol=",
};
```

## Fields

| Field                                                             | Type                                                              | Required                                                          | Description                                                       | Example                                                           |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `data`                                                            | [payments.V3Balance](../../../sdk/models/payments/v3balance.md)[] | :heavy_check_mark:                                                | N/A                                                               |                                                                   |
| `hasMore`                                                         | *boolean*                                                         | :heavy_check_mark:                                                | N/A                                                               | false                                                             |
| `next`                                                            | *string*                                                          | :heavy_minus_sign:                                                | N/A                                                               |                                                                   |
| `pageSize`                                                        | *number*                                                          | :heavy_check_mark:                                                | N/A                                                               | 15                                                                |
| `previous`                                                        | *string*                                                          | :heavy_minus_sign:                                                | N/A                                                               | YXVsdCBhbmQgYSBtYXhpbXVtIG1heF9yZXN1bHRzLol=                      |