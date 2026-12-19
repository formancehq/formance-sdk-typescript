# V2TransactionQueryTemplate

## Example Usage

```typescript
import { V2TransactionQueryTemplate } from "@formance/formance-sdk/sdk/models/ledger";

let value: V2TransactionQueryTemplate = {
  params: {
    pageSize: 100,
    sort: "id:desc",
  },
  resource: "transactions",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `body`                                                                                        | Record<string, *any*>                                                                         | :heavy_minus_sign:                                                                            | The filter expression the query evaluates                                                     |
| `description`                                                                                 | *string*                                                                                      | :heavy_minus_sign:                                                                            | Human-readable description of what the query returns                                          |
| `params`                                                                                      | [ledger.V2QueryParams](../../../sdk/models/ledger/v2queryparams.md)                           | :heavy_minus_sign:                                                                            | Parameters applied when running a query template                                              |
| `resource`                                                                                    | *"transactions"*                                                                              | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `vars`                                                                                        | Record<string, [ledger.V2QueryTemplateVar](../../../sdk/models/ledger/v2querytemplatevar.md)> | :heavy_minus_sign:                                                                            | Variables the query accepts, keyed by variable name                                           |