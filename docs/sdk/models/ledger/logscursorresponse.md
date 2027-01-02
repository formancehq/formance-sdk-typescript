# LogsCursorResponse

## Example Usage

```typescript
import { LogsCursorResponse } from "@formance/formance-sdk/sdk/models/ledger";

let value: LogsCursorResponse = {
  cursor: {
    data: [
      {
        data: {},
        date: new Date("2027-11-01T12:12:59.556Z"),
        hash:
          "9ee060170400f556b7e1575cb13f9db004f150a08355c7431c62bc639166431e",
        id: 1234,
        type: "SET_METADATA",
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

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `cursor`                                                                                  | [ledger.LogsCursorResponseCursor](../../../sdk/models/ledger/logscursorresponsecursor.md) | :heavy_check_mark:                                                                        | Paginated cursor wrapping the list of logs                                                |