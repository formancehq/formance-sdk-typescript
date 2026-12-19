# ErrorT

Request or server error. The HTTP status and code identify the failure.

## Example Usage

```typescript
import { ErrorT } from "@formance/formance-sdk/sdk/models/connectivity";

// No examples available for this model
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `details`                                                                           | *string*                                                                            | :heavy_minus_sign:                                                                  | Additional details; when structured, this string contains a JSON object.            |
| `errorCode`                                                                         | *string*                                                                            | :heavy_minus_sign:                                                                  | Machine-readable error code (e.g. `not_found`, `unauthorized`, `connector_missing`) |
| `errorMessage`                                                                      | *string*                                                                            | :heavy_minus_sign:                                                                  | N/A                                                                                 |