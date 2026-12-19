# V3GetAccountTypeResponse

## Example Usage

```typescript
import { V3GetAccountTypeResponse } from "@formance/formance-sdk/sdk/models/operations";

let value: V3GetAccountTypeResponse = {
  contentType: "<value>",
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [
      "<value 1>",
    ],
  },
  statusCode: 383338,
};
```

## Fields

| Field                                                                                                                                              | Type                                                                                                                                               | Required                                                                                                                                           | Description                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                                      | *string*                                                                                                                                           | :heavy_check_mark:                                                                                                                                 | HTTP response content type for this operation                                                                                                      |
| `errorResponse`                                                                                                                                    | [ledgerV3.ErrorResponse](../../../sdk/models/ledgerV3/errorresponse.md)                                                                            | :heavy_minus_sign:                                                                                                                                 | Bad request                                                                                                                                        |
| `forbidden`                                                                                                                                        | *string*                                                                                                                                           | :heavy_minus_sign:                                                                                                                                 | Insufficient permissions (missing required scope, or invalid/unknown/revoked request signature or batch mismatch with errorCode PERMISSION_DENIED) |
| `getAccountTypeResponse`                                                                                                                           | [ledgerV3.GetAccountTypeResponse](../../../sdk/models/ledgerV3/getaccounttyperesponse.md)                                                          | :heavy_minus_sign:                                                                                                                                 | Account type retrieved successfully                                                                                                                |
| `headers`                                                                                                                                          | Record<string, *string*[]>                                                                                                                         | :heavy_check_mark:                                                                                                                                 | N/A                                                                                                                                                |
| `statusCode`                                                                                                                                       | *number*                                                                                                                                           | :heavy_check_mark:                                                                                                                                 | HTTP response status code for this operation                                                                                                       |
| `rawResponse`                                                                                                                                      | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                                              | :heavy_check_mark:                                                                                                                                 | Raw HTTP response; suitable for custom response parsing                                                                                            |
| `unauthorized`                                                                                                                                     | *string*                                                                                                                                           | :heavy_minus_sign:                                                                                                                                 | Authentication required (missing or invalid JWT token, or missing mandatory request signature with errorCode UNAUTHENTICATED)                      |