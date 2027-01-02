# V2GetPipelineStateResponse

Pipeline information

## Example Usage

```typescript
import { V2GetPipelineStateResponse } from "@formance/formance-sdk/sdk/models/ledger";

let value: V2GetPipelineStateResponse = {
  data: {
    createdAt: new Date("2025-07-10T01:18:26.118Z"),
    exporterID: "<id>",
    id: "<id>",
    ledger: "<value>",
  },
};
```

## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `data`                                                        | [ledger.V2Pipeline](../../../sdk/models/ledger/v2pipeline.md) | :heavy_check_mark:                                            | N/A                                                           |