# Neuriy Auth SDK Integration Prompt

Copy and paste the prompt below into Cursor, GitHub Copilot, or any AI assistant inside your other projects (like `neuriy-art`) to automatically integrate the Neuriy nID authentication system.

---

### Copy Everything Below This Line:

**Role:** You are an expert Next.js and Firebase developer. Your task is to integrate the custom `@neuriy/auth` SDK into this project.

**Context:**
I have a custom authentication SDK located locally at `../id/nID/sdk`. This SDK wraps Firebase Auth and provides a React Provider, hooks, and login actions for Google, Yahoo, and Email/Password.

**Instructions:**
1. **Install the SDK:** Run the command `npm install ../id/nID/sdk` to link the SDK into this project.
2. **Setup Environment Variables:** Ensure the project has the Firebase configuration set up in its environment variables (e.g., `NEXT_PUBLIC_FIREBASE_API_KEY`, etc.).
3. **Initialize the SDK:** 
   - Create a file (e.g., `src/lib/neuriy-auth.ts`) where you call `initNeuriyAuth(config)` using my Firebase config. 
   - Make sure to import `initNeuriyAuth` from `@neuriy/auth`.
4. **Wrap the Application:**
   - In my main `layout.tsx` or `_app.tsx`, import `NeuriyAuthProvider` from `@neuriy/auth/react`.
   - Wrap the entire application with `<NeuriyAuthProvider>`. Make sure to call the initialization script *before* the provider mounts.
5. **Implement Login/Logout Components:**
   - Create a Login button that calls `signInWithGoogle()` and `signInWithYahoo()` from `@neuriy/auth`.
   - Create a Logout button that calls `signOut()` from `@neuriy/auth`.
   - Use the `useNeuriyAuth()` hook from `@neuriy/auth/react` to check if the user is logged in (`user`) and display their profile information (like `user.displayName` or `user.email`).

Please provide the exact terminal commands and code changes needed to complete these 5 steps in my current project.

## How to use in another app

Install:
```bash
npm install @neuriy/auth
```

Init once:
```ts
initNeuriyAuth({ apiKey: '...', authDomain: '...', projectId: '...' });
```

Use the hook:
```tsx
const { user, loading } = useNeuriyAuth();
```

Publish to npm when ready:
```bash
cd sdk && npm publish --access public
```
