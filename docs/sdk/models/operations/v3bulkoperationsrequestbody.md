# V3BulkOperationsRequestBody


## Supported Types

### `ledgerV3.BulkElement[]`

```typescript
const value: ledgerV3.BulkElement[] = [
  {
    action: "DELETE_METADATA",
    data: {
      key: "<key>",
      targetId: 708452,
      targetType: "TRANSACTION",
    },
  },
];
```

### `ledgerV3.SignedBulkRequest`

```typescript
const value: ledgerV3.SignedBulkRequest = {
  payload: "<value>",
  request: [],
};
```

