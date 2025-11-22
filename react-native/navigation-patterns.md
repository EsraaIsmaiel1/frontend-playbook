# Navigation Patterns (React Navigation)

### 1. Root Navigator
Contains:
- Auth Stack
- App Stack
- Splash Screen

### 2. Authentication Flow
- Splash → check token
- If token → App
- Else → Auth

### 3. Deep Linking
Configure for:
- Email verification
- Magic links
- Notifications

### 4. Best Practices
- Each navigator in its own file
- Use TypeScript for route params
- Avoid anonymous functions in screens
- Keep navigation declarative, not imperative
