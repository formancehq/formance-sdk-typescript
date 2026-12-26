# LedgerStorage

Storage backend the ledgers are held in

## Example Usage

```typescript
import { LedgerStorage } from "@formance/formance-sdk/sdk/models/ledger";

let value: LedgerStorage = {
  driver: "<value>",
  ledgers: [
    "<value 1>",
  ],
};
```

## Fields

| Field                                             | Type                                              | Required                                          | Description                                       |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| `driver`                                          | *string*                                          | :heavy_check_mark:                                | Name of the storage driver backing the ledgers    |
| `ledgers`                                         | *string*[]                                        | :heavy_check_mark:                                | Names of the ledgers held in this storage backend |