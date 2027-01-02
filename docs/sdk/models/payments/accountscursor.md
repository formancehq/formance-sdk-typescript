# AccountsCursor

OK

## Example Usage

```typescript
import { AccountsCursor } from "@formance/formance-sdk/sdk/models/payments";

let value: AccountsCursor = {
  cursor: {
    data: [
      {
        accountName: "<value>",
        connectorID: "<id>",
        createdAt: new Date("2026-11-09T13:46:34.684Z"),
        defaultAsset: "<value>",
        defaultCurrency: "<value>",
        id: "<id>",
        metadata: null,
        raw: {},
        reference: "<value>",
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

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `cursor`                                                                              | [payments.AccountsCursorCursor](../../../sdk/models/payments/accountscursorcursor.md) | :heavy_check_mark:                                                                    | Paginated cursor wrapping the list of accounts                                        |