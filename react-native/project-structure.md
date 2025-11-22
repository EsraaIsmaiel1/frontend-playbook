# React Native Project Structure

Recommended structure for scalable RN apps:

```
app/
├── components/
├── screens/
├── navigation/
├── hooks/
├── services/
├── store/
├── utils/
├── assets/
└── types/
```

### 📌 Folder Rules

#### **screens/**

- One screen = one folder
- Screen should contain UI only
- Logic goes into hooks

#### **hooks/**

- Custom business logic
- API logic using React Query
- Reusable logic shared across screens

#### **store/**

- Zustand store (preferred over Context for heavy data)
- Only global state (auth/session/theme)

#### **services/**

- API client (axios instance)
- Endpoints

#### **navigation/**

- Centralized navigation setup
- Root navigator + stack/tab navigators

---

### 🔑 Key Principles

- Keep components small
- Separate UI from logic
- Never call APIs directly inside screens
- Cache data using React Query
- Place reusable logic in hooks
