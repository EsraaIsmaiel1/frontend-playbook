# React Native Performance Tips

### Lists
- Use FlatList instead of ScrollView for long lists (FlashList package by Shopify is an excellent example)
- Provide stable `keyExtractor`
- Use `getItemLayout` when possible

### Rendering
- Use `React.memo` for heavy components
- Wrap callbacks with `useCallback`
- Wrap values with `useMemo`
- Avoid inline objects/styles

### Navigation
- Use `useFocusEffect` instead of `useEffect`
- Avoid expensive re-renders when switching screens

### Networking
- Cache with React Query
- Use pagination / infinite scrolling

### Images
- Use `FastImage` (if not using Expo)
- Preload images when possible