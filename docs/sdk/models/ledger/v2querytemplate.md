# V2QueryTemplate

A query template. `resource` selects which parameters apply.


## Supported Types

### `ledger.V2AccountQueryTemplate`

```typescript
const value: ledger.V2AccountQueryTemplate = {
  params: {
    pageSize: 100,
    sort: "id:desc",
  },
  resource: "accounts",
};
```

### `ledger.V2LogQueryTemplate`

```typescript
const value: ledger.V2LogQueryTemplate = {
  params: {
    pageSize: 100,
    sort: "id:desc",
  },
  resource: "logs",
};
```

### `ledger.V2TransactionQueryTemplate`

```typescript
const value: ledger.V2TransactionQueryTemplate = {
  params: {
    pageSize: 100,
    sort: "id:desc",
  },
  resource: "transactions",
};
```

### `ledger.V2VolumeQueryTemplate`

```typescript
const value: ledger.V2VolumeQueryTemplate = {
  params: {
    pageSize: 100,
    sort: "id:desc",
  },
  resource: "volumes",
};
```

