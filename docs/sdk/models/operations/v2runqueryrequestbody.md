# V2RunQueryRequestBody

## Example Usage

```typescript
import { V2RunQueryRequestBody } from "@formance/formance-sdk/sdk/models/operations";

let value: V2RunQueryRequestBody = {
  params: {
    pageSize: 100,
    sort: "id:desc",
  },
};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `cursor`                                                                                                               | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | N/A                                                                                                                    |
| `params`                                                                                                               | [ledger.V2RunQueryParams](../../../sdk/models/ledger/v2runqueryparams.md)                                              | :heavy_minus_sign:                                                                                                     | Parameter overrides applied when running a query template. `insertionDate` and `groupBy` only apply to volume queries. |
| `vars`                                                                                                                 | Record<string, *string*>                                                                                               | :heavy_minus_sign:                                                                                                     | N/A                                                                                                                    |