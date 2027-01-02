# AttemptResponse

## Example Usage

```typescript
import { AttemptResponse } from "@formance/formance-sdk/sdk/models/webhooks";

let value: AttemptResponse = {
  data: {
    config: {
      active: true,
      createdAt: new Date("2025-07-04T17:45:25.388Z"),
      endpoint: "https://example.com",
      eventTypes: [
        "TYPE1",
        "TYPE2",
      ],
      id: "8632b3d4-b624-4cd0-8286-c8bbbd5a999f",
      secret: "V0bivxRWveaoz08afqjU6Ko/jwO0Cb+3",
      updatedAt: new Date("2025-06-29T18:59:03.070Z"),
    },
    createdAt: new Date("2027-04-14T15:26:46.687Z"),
    id: "1e575769-e005-401b-be00-67706c5f1f6c",
    payload: "{\"data\":\"test\"}",
    retryAttempt: 1,
    status: "success",
    statusCode: 200,
    updatedAt: new Date("2025-10-10T22:35:11.180Z"),
    webhookID: "16c72c96-cbb3-40c5-be46-e81556a05261",
  },
};
```

## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `data`                                                      | [webhooks.Attempt](../../../sdk/models/webhooks/attempt.md) | :heavy_check_mark:                                          | A single delivery attempt made against a webhook endpoint   |