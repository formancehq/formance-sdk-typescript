# BankAccountResponse

OK

## Example Usage

```typescript
import { BankAccountResponse } from "@formance/formance-sdk/sdk/models/payments";

let value: BankAccountResponse = {
  data: {
    country: "Sweden",
    createdAt: new Date("2026-03-16T20:38:53.838Z"),
    id: "<id>",
    name: "<value>",
  },
};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `data`                                                                | [payments.BankAccount](../../../sdk/models/payments/bankaccount.md)   | :heavy_check_mark:                                                    | A bank account registered with Formance and forwardable to connectors |