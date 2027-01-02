# V2ListRunsResponse

## Example Usage

```typescript
import { V2ListRunsResponse } from "@formance/formance-sdk/sdk/models/orchestration";

let value: V2ListRunsResponse = {
  cursor: {
    data: [
      {
        createdAt: new Date("2027-03-01T11:00:28.776Z"),
        id: "<id>",
        terminated: false,
        updatedAt: new Date("2026-03-17T06:36:05.315Z"),
        workflowID: "<id>",
      },
    ],
    hasMore: false,
    next: "",
    pageSize: 15,
    previous: "YXVsdCBhbmQgYSBtYXhpbXVtIG1heF9yZXN1bHRzLol=",
  },
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `cursor`                                                                                                | [orchestration.V2ListRunsResponseCursor](../../../sdk/models/orchestration/v2listrunsresponsecursor.md) | :heavy_check_mark:                                                                                      | Paginated cursor wrapping the list of runs                                                              |