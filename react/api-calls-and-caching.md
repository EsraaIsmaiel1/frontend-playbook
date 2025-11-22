# API Layer + Caching

## API Layer

- Create a single axios instance
- Add interceptors for token refresh
- Keep API calls out of UI components

## Caching (React Query)

- Use `useQuery` for fetching
- Use `useMutation` for writes
- Use `useInfiniteQuery` for apis with pagination
- Enable retries for network issues
- Prefetch data on important screens
- Invalidate only affected cache keys

### Example Cache

```typescript
'user';
'orders';
[('product', id)];
[('transactions', page)];
```
