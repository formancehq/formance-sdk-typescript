# EvaluationsCursorResponse

OK

## Example Usage

```typescript
import { EvaluationsCursorResponse } from "@formance/formance-sdk/sdk/models/reconciliation";

let value: EvaluationsCursorResponse = {
  cursor: {
    data: [
      {
        createdAt: new Date("2027-11-21T19:22:16.781Z"),
        endedAt: new Date("2026-08-09T11:16:20.510Z"),
        id: "087c8a45-faf8-4896-a222-ee678800f48b",
        result: "FAIL",
        ruleID: "9dbf5587-bdbb-40db-99f5-e380ea507731",
        startedAt: new Date("2026-10-19T04:51:45.809Z"),
      },
    ],
    hasMore: true,
    pageSize: 66303,
  },
};
```

## Fields

| Field                                                                                                                   | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `cursor`                                                                                                                | [reconciliation.EvaluationsCursorResponseCursor](../../../sdk/models/reconciliation/evaluationscursorresponsecursor.md) | :heavy_check_mark:                                                                                                      | Paginated cursor wrapping the list of evaluations                                                                       |