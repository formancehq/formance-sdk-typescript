# V3ListAccountsLedgerV3Response

## Example Usage

```typescript
import { V3ListAccountsLedgerV3Response } from "@formance/formance-sdk/sdk/models/operations";

let value: V3ListAccountsLedgerV3Response = {
  contentType: "<value>",
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
    ],
  },
  statusCode: 560430,
};
```

## Fields

| Field                                                                                                                                              | Type                                                                                                                                               | Required                                                                                                                                           | Description                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                                      | *string*                                                                                                                                           | :heavy_check_mark:                                                                                                                                 | HTTP response content type for this operation                                                                                                      |
| `errorResponse`                                                                                                                                    | [ledgerV3.ErrorResponse](../../../sdk/models/ledgerV3/errorresponse.md)                                                                            | :heavy_minus_sign:                                                                                                                                 | Bad request                                                                                                                                        |
| `forbidden`                                                                                                                                        | *string*                                                                                                                                           | :heavy_minus_sign:                                                                                                                                 | Insufficient permissions (missing required scope, or invalid/unknown/revoked request signature or batch mismatch with errorCode PERMISSION_DENIED) |
| `headers`                                                                                                                                          | Record<string, *string*[]>                                                                                                                         | :heavy_check_mark:                                                                                                                                 | N/A                                                                                                                                                |
| `statusCode`                                                                                                                                       | *number*                                                                                                                                           | :heavy_check_mark:                                                                                                                                 | HTTP response status code for this operation                                                                                                       |
| `rawResponse`                                                                                                                                      | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                                              | :heavy_check_mark:                                                                                                                                 | Raw HTTP response; suitable for custom response parsing                                                                                            |
| `unauthorized`                                                                                                                                     | *string*                                                                                                                                           | :heavy_minus_sign:                                                                                                                                 | Authentication required (missing or invalid JWT token, or missing mandatory request signature with errorCode UNAUTHENTICATED)                      |
| `object`                                                                                                                                           | [operations.V3ListAccountsLedgerV3ResponseBody](../../../sdk/models/operations/v3listaccountsledgerv3responsebody.md)                              | :heavy_minus_sign:                                                                                                                                 | List of accounts                                                                                                                                   |