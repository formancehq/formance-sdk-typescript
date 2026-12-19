# PatchConnectionResponse

## Example Usage

```typescript
import { PatchConnectionResponse } from "@formance/formance-sdk/sdk/models/operations";

let value: PatchConnectionResponse = {
  contentType: "<value>",
  statusCode: 230029,
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `connection`                                                              | [connectivity.Connection](../../../sdk/models/connectivity/connection.md) | :heavy_minus_sign:                                                        | Patched                                                                   |
| `contentType`                                                             | *string*                                                                  | :heavy_check_mark:                                                        | HTTP response content type for this operation                             |
| `statusCode`                                                              | *number*                                                                  | :heavy_check_mark:                                                        | HTTP response status code for this operation                              |
| `rawResponse`                                                             | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)     | :heavy_check_mark:                                                        | Raw HTTP response; suitable for custom response parsing                   |