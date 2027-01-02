# ConfigInfo

Configuration and version information for the ledger server

## Example Usage

```typescript
import { ConfigInfo } from "@formance/formance-sdk/sdk/models/ledger";

let value: ConfigInfo = {
  config: {
    storage: {
      driver: "<value>",
      ledgers: [],
    },
  },
  server: "<value>",
  version: "<value>",
};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `config`                                              | [ledger.Config](../../../sdk/models/ledger/config.md) | :heavy_check_mark:                                    | Configuration the ledger server is running with       |
| `experimentalFeatures`                                | *string*[]                                            | :heavy_minus_sign:                                    | Experimental feature flags enabled on this deployment |
| `server`                                              | *string*                                              | :heavy_check_mark:                                    | Name of the server serving the API                    |
| `version`                                             | *string*                                              | :heavy_check_mark:                                    | Version of the ledger service                         |