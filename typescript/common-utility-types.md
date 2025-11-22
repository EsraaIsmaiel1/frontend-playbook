# Common Utility Types

- `Partial<T>` → makes all fields optional
- `Required<T>` → opposite of Partial
- `Pick<T, K>` → select specific fields
- `Omit<T, K>` → remove fields
- `Record<K, T>` → key-value structure
- `Readonly<T>` → prevent mutation

### Examples

```typescript
type UserPreview = Pick<User, 'id' | 'name'>;

type UserUpdate = Partial<User>;
```
