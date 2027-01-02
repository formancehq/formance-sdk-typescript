# EvaluationResponse

OK

## Example Usage

```typescript
import { EvaluationResponse } from "@formance/formance-sdk/sdk/models/reconciliation";

let value: EvaluationResponse = {
  data: {
    createdAt: new Date("2027-06-11T01:43:18.600Z"),
    endedAt: new Date("2027-05-23T10:06:15.185Z"),
    id: "76dccc4a-8e59-4884-a3fa-e954ada44d1b",
    result: "PASS",
    ruleID: "e8871683-a49f-4f15-96b2-af04fb1d745f",
    startedAt: new Date("2026-11-16T06:30:36.208Z"),
  },
};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `data`                                                                        | [reconciliation.Evaluation](../../../sdk/models/reconciliation/evaluation.md) | :heavy_check_mark:                                                            | One run of a rule, carrying its outcome and cost                              |