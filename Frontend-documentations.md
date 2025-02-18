## Directory Structure Proposal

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
	├── components/
	│   ├── ui/                 　　　　# Shadcn/ui components
	│   │
	│   ├── features/           　　　　# Feature-specific components
	│	  │   ├── modal.tsx              # Common modal component
	│	  │   ├── rsvp/.                 # RSVP-related
	│   │   ├── event/　　　　　　　　　# ⭐️(Consultation) Should components be split by screen?
	│   │   │   ├── announce/   　　　　# Announcement feature related
	│   │   │   │   ├── AnnounceCard.tsx
	│   │   │   │   └── AnnounceReply.tsx
	│   │   │   │
	│   │   │   ├── timeline/          # Timeline feature related
	│   │   │   ├── album/             # Album feature related
	│   │   │   └── common/            # Common components for event pages
	│   │   └── mypage/
	│   │       ├── profile.tsx        # Profile related
	│   │       ├── family.tsx         # Family related
	│   │       │   ├── FamilyCard.tsx 
	│   │       │   └── FamilyEditModal.tsx
	│   │       │   └── FamilyDeleteModal.tsx
	│   │       └── groups/            # Groups related
	│   │           └── GroupCard.tsx
	│   │
	│   └── layouts/                   # Layout components
	│       ├── Header.tsx
	│       └── Footer.tsx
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

## 命名規則

```
- コンポーネント: PascalCase (例: MyPage.tsx)
- 一般関数: camelCase (例: formatDate.ts)
- カスタム変数(Tailwindのカスタムなど)、typeファイル : kebab-case(例: background-light)
- 定数: SCREAMING_SNAKE_CASE (例: API_ENDPOINTS.ts)
- ページ: page.tsx
- レイアウト: layout.tsx
- ローディング: loading.tsx
- エラー: error.tsx
- 404: not-found.tsx
```

### 型定義

- インターフェース:

```tsx
interface IUserData {
  id: string;
  name: string;
}
```

- 型エイリアス:

```tsx
type UserProfileType = {
  userData: IUserData;
  settings: IUserSettings;
}
```

## コンポーネントの分割基準 (AIに聞きました。他にご意見あればください)

- 1ファイル100行を超える場合は分割を検討
- 3階層以上のネストがある場合は分割を検討
- 同じコードパターンが2回以上出現する場合は共通化を検討

## スタイリング

- `prettier-plugin-tailwindcss` を使用 (Tailwind CSS のクラス名の並び順を自動的に整えてくれるツール)
- ⭐️共通スタイルはcnユーティリティを使用する？私は使ったことない！

```tsx
import { cn } from "@/lib/utils";

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: "primary" | "secondary";
}

const Button = ({ className, variant = "primary", ...props }: ButtonProps) => {
  return (
    <button
      className={cn(
        "px-4 py-2 rounded-lg",
        variant === "primary" && "bg-blue-500 text-white",
        variant === "secondary" && "bg-gray-200 text-gray-800",
        className
      )}
      {...props}
    />
  );
};

```

## パフォーマンス考慮事項

- 大きな配列の処理には useMemo を使用 ※必要に応じて
- イベントハンドラには useCallback を使用 ※必要に応じて
- 画像は next/image を使用
- 必要に応じて Suspense と loading.tsx を活用

## エラーハンドリング

- server actionのエラー取り扱い
    
    →Server Actionでは `useActionState` を使ってエラーハンドリングするのが良さそう 👍🏻
    
    - ソースコード例 (Next公式)
        - Server Action 定義
            
            ```jsx
            'use server'
            
            import { z } from 'zod'
            
            // Define a schema for input validation
            const FormSchema = z.object({
              email: z.string().email('Invalid email address')
            })
            
            export async function submitForm(prevState: any, formData: FormData) {
              try {
                // Validate input
                const validatedFields = FormSchema.safeParse({
                  email: formData.get('email')
                })
            
                // Check for validation errors
                if (!validatedFields.success) {
                  return {
                    errors: validatedFields.error.flatten().fieldErrors,
                    message: 'Invalid input. Please check the form.',
                    success: false
                  }
                }
            
                // Simulate an operation that might fail
                await someRiskyOperation(validatedFields.data.email)
            
                return {
                  message: 'Form submitted successfully!',
                  success: true
                }
              } catch (error) {
                // Log the error (in a real app, use a proper logging service)
                console.error('Form submission error:', error)
            
                // Return a user-friendly error message
                return {
                  message: error instanceof Error 
                    ? error.message 
                    : 'An unexpected error occurred. Please try again.',
                  success: false
                }
              }
            }
            
            // Simulated risky operation
            async function someRiskyOperation(email: string) {
              // Simulate a potential failure
              if (email.includes('test')) {
                throw new Error('Cannot submit test emails')
              }
              
              // Simulate async operation
              await new Promise(resolve => setTimeout(resolve, 1000))
            }
            ```
            
        - Server Action 呼び出し
            
            ```jsx
            'use client'
            
            import { useActionState } from 'react'
            import { submitForm } from './action'
            import { Button } from '@/components/ui/button'
            
            export default function FormComponent() {
              const [state, formAction] = useActionState(submitForm, {
                message: null,
                success: false,
                errors: {}
              })
            
              return (
                <form action={formAction} className="space-y-4">
                  <input 
                    type="email" 
                    name="email" 
                    required 
                    className="border p-2 w-full"
                    placeholder="Enter your email"
                  />
                  
                  <Button type="submit">Submit</Button>
            
                  {state.message && (
                    <div className={`
                      p-3 rounded 
                      ${state.success 
                        ? 'bg-green-100 text-green-800' 
                        : 'bg-red-100 text-red-800'
                      }
                    `}>
                      {state.message}
                    </div>
                  )}
            
                  {state.errors?.email && (
                    <div className="text-red-500">
                      {state.errors.email}
                    </div>
                  )}
                </form>
              )
            }
            ```
            

参考 : https://nextjs.org/docs/app/building-your-application/routing/error-handling

- 401エラー
    
    各API呼び出し前に認証確認をする
    

## 👶🏻 🎈その他共有したいこと

### 👉🏻 Backendとのデータ連携は基本的に `Server Action` を使用する

- **参考: Server Actionについて**
    
    https://nextjs.org/docs/13/app/api-reference/functions/server-actions
    
    https://react.dev/reference/react/useActionState
    

### 👉🏻 なるべくServer componentを使用