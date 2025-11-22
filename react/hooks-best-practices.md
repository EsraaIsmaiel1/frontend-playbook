# Hooks Best Practices

### Custom Hooks
- Start with `use`
- Keep each hook focused
- Return objects, not arrays
- Separate UI logic from business logic

### useEffect Rules
- Never fetch inside useEffect → useQuery instead
- Always provide dependencies
- Cleanup subscriptions & listeners

### Performance
- useCallback for handlers
- useMemo for computed values
- React.memo for child components
