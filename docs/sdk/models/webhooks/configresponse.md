# ConfigResponse

## Example Usage

```typescript
import { ConfigResponse } from "@formance/formance-sdk/sdk/models/webhooks";

let value: ConfigResponse = {
  data: {
    active: true,
    createdAt: new Date("2025-11-14T06:51:54.168Z"),
    endpoint: "https://example.com",
    eventTypes: [
      "TYPE1",
      "TYPE2",
    ],
    id: "b8e390eb-003d-4426-ad52-6efeacc557f0",
    secret: "V0bivxRWveaoz08afqjU6Ko/jwO0Cb+3",
    updatedAt: new Date("2026-04-06T12:26:55.673Z"),
  },
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `data`                                                                    | [webhooks.WebhooksConfig](../../../sdk/models/webhooks/webhooksconfig.md) | :heavy_check_mark:                                                        | A webhook endpoint together with the event types it subscribes to         |