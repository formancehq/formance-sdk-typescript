# IngestionStatus

## Example Usage

```typescript
import { IngestionStatus } from "@formance/formance-sdk/sdk/models/connectivity";

let value: IngestionStatus = {};
```

## Fields

| Field                                                                                                                                                         | Type                                                                                                                                                          | Required                                                                                                                                                      | Description                                                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `progress`                                                                                                                                                    | [connectivity.IngestionProgress](../../../sdk/models/connectivity/ingestionprogress.md)                                                                       | :heavy_minus_sign:                                                                                                                                            | N/A                                                                                                                                                           |
| `state`                                                                                                                                                       | [connectivity.State](../../../sdk/models/connectivity/state.md)                                                                                               | :heavy_minus_sign:                                                                                                                                            | Last recorded ingestion state; it can be stale. paused can represent requested suspension before ingestion exists. finished is successful bounded completion. |