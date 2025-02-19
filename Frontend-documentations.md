# Project Structure & Guidelines

<details>
<summary>📁 Directory Structure</summary>

```
src/
  ├── app/
  │   ├── page.tsx                   # Root page (checks login status and redirects to respective pages)
  │   ├── layout.tsx                 # Root layout
  │   ├── not-found.tsx              # 404 page
  │   ├── (auth)/                    # Routes requiring authentication
  │   │   ├── mypage/
  │   │   │   └── page.tsx           # My Page
  │   │   ├── event/
  │   │   │   └── [eventId]/        
  │   │   │   　　 ├── page.tsx.      # Event page (event-home)
  │   │   │   　　 ├── album/         # Album page
  |   |   |  
  │   │   └── not-found.tsx          # Authenticated user 404 page (if needed)
  │   │
  │   ├── (public)/                  # Routes not requiring authentication
  │   │   ├── page.tsx               # Landing page
  │   │   └── not-found.tsx          # Non-authenticated user 404 page (if needed)
  │   │
  │   └── api/                       # API routes
  │       └── [route]/
  │           └── route.ts
  │	├── components/
  │	│   ├── ui/                 　　　　# Shadcn/ui components
  │	│   │
  │	│   ├── features/           　　　　# Feature-specific components
  │	│	  │   ├── modal.tsx              # Common modal component
  │	│	  │   ├── rsvp/.                 # RSVP-related
  │	│   │   ├── event/　　　　　　　　　  # Should components be split by screen?
  │	│   │   │   ├── announce/   　　　　# Announcement feature related
  │	│   │   │   │   ├── announce-card.tsx
  │	│   │   │   │   └── announce-reply.tsx
  │	│   │   │   │
  │	│   │   │   ├── timeline/          # Timeline feature related
  │	│   │   │   ├── album/             # Album feature related
  │	│   │   │   └── common/            # Common components for event pages
  │	│   │   └── my-page/
  │	│   │       ├── profile.tsx        # Profile related
  │	│   │       ├── family.tsx         # Family related
  │	│   │       │   ├── family-card.tsx 
  │	│   │       │   └── family-edit-modal.tsx
  │	│   │       │   └── family-delete-modal.tsx
  │	│   │       └── groups/            # Groups related
  │	│   │           └── group-card.tsx
  │	│   │
  │	│   └── layouts/                   # Layout components
  │	│       ├── header.tsx
  │	│       └── footer.tsx
  │
  ├── lib/
      ├── actions/                   # Server Actions
          ├── event/
              ├── album.ts           # ⭐️(Consultation) Should be split by screen or by functionality (CRUD)?
              ├── timeline.ts
          ├── announce/
              ├── announce.ts
          ├── mypage/
              └── myPage.ts
      ├── api/                       # API related
      │   └── axios.ts
      └── utils/                     # Utility functions
  │
  ├── hooks/                         # Custom hooks
  │
  ├── types/                         # Type definitions // Split by screen
  │   ├── event.d.ts
  │   └── my-page.d.ts
  │
  ├── constants/                     # Constants
  │   └── config.ts
  │
  ├── globals.css                    # Global styles
  │
  ├── store/                         # Global state management (Zustand store)
  └── public/                        # Static files
      ├── images/
      └── icons/
```
</details>

<details>
<summary>📝 Naming Conventions</summary>

- Components: PascalCase (e.g., `MyPage.tsx`)
- Functions: camelCase (e.g., `formatDate.ts`)
- Variables/Types: kebab-case (e.g., `background-light`)
- Constants: SCREAMING_SNAKE_CASE (e.g., `API_ENDPOINTS.ts`)
- Special files:
  - `page.tsx`
  - `layout.tsx`
  - `loading.tsx`
  - `error.tsx`
  - `not-found.tsx`

### Type Definitions
```typescript
// Interface
interface IUserData {
  id: string;
  name: string;
}

// Type Alias
type UserProfileType = {
  userData: IUserData;
  settings: IUserSettings;
}
```
</details>

<details>
<summary>🔄 Component Guidelines</summary>

- Split file if it exceeds 100 lines
- Split file if there are 3+ levels of nesting
- Abstract common patterns that appear more than twice
</details>

<details>
<summary>🎨 Styling</summary>

- Use prettier-plugin-tailwindcss for class ordering
</details>

<details>
<summary>⚡ Performance</summary>

- Use `useMemo` for large arrays
- Use `useCallback` for event handlers
- Use `next/image` for images
- Utilize `Suspense` and `loading.tsx`
</details>

<details>
<summary>🚨 Error Handling</summary>

### Server Actions Error Handling
```typescript
'use server'

import { z } from 'zod'

const FormSchema = z.object({
  email: z.string().email('Invalid email address')
})

export async function submitForm(prevState: any, formData: FormData) {
  try {
    const validatedFields = FormSchema.safeParse({
      email: formData.get('email')
    })

    if (!validatedFields.success) {
      return {
        errors: validatedFields.error.flatten().fieldErrors,
        message: 'Invalid input. Please check the form.',
        success: false
      }
    }

    return {
      message: 'Success!',
      success: true
    }
  } catch (error) {
    return {
      message: error instanceof Error ? error.message : 'An unexpected error occurred',
      success: false
    }
  }
}
```

### Client Component Usage
```typescript
'use client'

import { useActionState } from 'react'
import { submitForm } from './action'

export default function FormComponent() {
  const [state, formAction] = useActionState(submitForm, {
    message: null,
    success: false,
    errors: {}
  })

  return (
    <form action={formAction}>
      {/* Form contents */}
    </form>
  )
}
```
</details>

<details>
<summary>📌 Best Practices</summary>

1. Use Server Components by default
2. Use Server Actions for data operations
3. Check authentication before API calls

### Resources
- [Server Actions Documentation](https://nextjs.org/docs/app/api-reference/functions/server-actions)
- [Error Handling Guide](https://nextjs.org/docs/app/building-your-application/routing/error-handling)
</details>