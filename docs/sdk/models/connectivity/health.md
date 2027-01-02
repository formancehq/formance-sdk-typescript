# Health

## Example Usage

```typescript
import { Health } from "@formance/formance-sdk/sdk/models/connectivity";

let value: Health = {
  storage: "<value>",
};
```

## Fields

| Field                                                   | Type                                                    | Required                                                | Description                                             |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `storage`                                               | *string*                                                | :heavy_check_mark:                                      | OK when storage is ready, otherwise storage unavailable |