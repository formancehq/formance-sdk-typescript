# ConfigsResponse

## Example Usage

```typescript
import { ConfigsResponse } from "@formance/formance-sdk/sdk/models/webhooks";

let value: ConfigsResponse = {
  cursor: {
    data: [
      {
        active: true,
        createdAt: new Date("2027-10-04T00:28:07.888Z"),
        endpoint: "https://example.com",
        eventTypes: [
          "TYPE1",
          "TYPE2",
        ],
        id: "12a4490a-393a-4397-99d6-0654e8a25ec4",
        secret: "V0bivxRWveaoz08afqjU6Ko/jwO0Cb+3",
        updatedAt: new Date("2025-09-22T02:31:03.963Z"),
      },
    ],
    hasMore: false,
  },
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `cursor`                                                                                | [webhooks.ConfigsResponseCursor](../../../sdk/models/webhooks/configsresponsecursor.md) | :heavy_check_mark:                                                                      | Paginated cursor wrapping the list of configurations                                    |