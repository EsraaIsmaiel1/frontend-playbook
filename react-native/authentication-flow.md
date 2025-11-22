# Authentication Flow

### Core Requirements
- Secure token storage
- Refresh tokens
- Auto-login
- Auto-logout on expiration
- Protected routes

### Recommended Flow
1. App loads → fetch token from storage
2. Validate token with backend
3. If valid → navigate to App Stack
4. If invalid → navigate to Auth Stack
5. On API calls → attach JWT via interceptor
6. On 401 → attempt token refresh
7. If refresh fails → logout user

### Best Practices
- Store tokens in SecureStore (Expo)
- Never store tokens in Redux/Zustand
- Use React Query for caching user profile
