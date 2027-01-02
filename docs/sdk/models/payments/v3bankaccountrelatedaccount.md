# V3BankAccountRelatedAccount

## Example Usage

```typescript
import { V3BankAccountRelatedAccount } from "@formance/formance-sdk/sdk/models/payments";

let value: V3BankAccountRelatedAccount = {
  accountID: "<id>",
  createdAt: new Date("2027-09-07T03:04:53.027Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `accountID`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | Identifier of the provider-side account                                                       |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the bank account was forwarded to this provider                                          |