# V2GetExporterStateResponse

Exporter information

## Example Usage

```typescript
import { V2GetExporterStateResponse } from "@formance/formance-sdk/sdk/models/ledger";

let value: V2GetExporterStateResponse = {
  data: {
    config: {},
    createdAt: new Date("2026-02-25T23:45:35.396Z"),
    driver: "<value>",
    id: "<id>",
  },
};
```

## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `data`                                                        | [ledger.V2Exporter](../../../sdk/models/ledger/v2exporter.md) | :heavy_check_mark:                                            | N/A                                                           |