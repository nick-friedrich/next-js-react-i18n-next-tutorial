# Next.js 15 i18n Tutorial: Complete Setup with TypeScript

Build a production-ready multilingual Next.js 15 app with type-safe translations, clean URLs, and perfect developer experience.

## What We'll Build

- 🌐 **Clean URLs**: English at root (`/blog`), other languages with prefix (`/de/blog`)
- 🎯 **Type Safety**: Full TypeScript support with auto-completion for translation keys
- 📁 **Organized Structure**: Multiple translation files with nested keys
- 🚀 **Great DX**: Auto-detection, language switching, and VS Code integration

## Prerequisites

- Next.js 15 app with TypeScript
- Basic understanding of Next.js App Router

## Step 1: Install Dependencies

First, let's install the required packages:

```bash
npm install i18next react-i18next i18next-browser-languagedetector i18next-resources-to-backend accept-language

npm install -D @types/accept-language
```

## Step 2: Create Translation Files

Let's start by creating our translation structure. Create the following directories and files:

```
lib/i18n/locales/
├── en/
│   ├── common.json
│   └── home.json
├── de/
│   ├── common.json
│   └── home.json
```

**File: `lib/i18n/locales/en/common.json`**

```json
{
  "site": {
    "title": "My Application",
    "description": "A modern multilingual Next.js app"
  },
  "nav": {
    "home": "Home",
    "about": "About",
    "contact": "Contact"
  },
  "actions": {
    "save": "Save",
    "cancel": "Cancel",
    "delete": "Delete"
  }
}
```

**File: `lib/i18n/locales/en/home.json`**

```json
{
  "welcome": "Welcome to our website!",
  "description": "This is a multilingual website built with Next.js 15 and i18next.",
  "features": {
    "title": "Features",
    "fast": "Lightning fast",
    "secure": "Secure by default",
    "scalable": "Infinitely scalable"
  }
}
```

**File: `lib/i18n/locales/de/common.json`**

```json
{
  "site": {
    "title": "Meine Anwendung",
    "description": "Eine moderne mehrsprachige Next.js-App"
  },
  "nav": {
    "home": "Startseite",
    "about": "Über uns",
    "contact": "Kontakt"
  },
  "actions": {
    "save": "Speichern",
    "cancel": "Abbrechen",
    "delete": "Löschen"
  }
}
```

**File: `lib/i18n/locales/de/home.json`**

```json
{
  "welcome": "Willkommen auf unserer Website!",
  "description": "Dies ist eine mehrsprachige Website, die mit Next.js 15 und i18next erstellt wurde.",
  "features": {
    "title": "Funktionen",
    "fast": "Blitzschnell",
    "secure": "Sicher by default",
    "scalable": "Unendlich skalierbar"
  }
}
```

## Step 3: Configure i18n Settings

Now let's create our configuration file that defines supported languages and settings:

**File: `lib/i18n/settings.ts`**

```typescript
export const defaultLanguage = 'en'
export const languages = ['en', 'de', 'fr', 'es'] as const
export const defaultNS = 'common'
export const cookieName = 'i18next'
export const headerName = 'x-i18next-current-language'

export type Language = typeof languages[number]

// Helper to check if a language is the default
export const isDefaultLanguage = (lng: string): boolean => lng === defaultLanguage

// Helper to get the path with language prefix
export function getLocalizedPath(path: string, lng: Language): string {
  const cleanPath = path.startsWith('/') ? path : `/${path}`
  return isDefaultLanguage(lng) ? cleanPath : `/${lng}${cleanPath}`
}

// Helper to extract language from path
export function extractLanguageFromPath(path: string): Language | null {
  const segments = path.split('/').filter(Boolean)
  const firstSegment = segments[0]
  
  if (languages.includes(firstSegment as Language)) {
    return firstSegment as Language
  }
  
  return null
}
```

## Step 4: Setup Middleware for Language Detection and URL Rewriting

The middleware will handle language detection and URL rewriting for clean URLs:

**File: `middleware.ts`**

```typescript
import { NextRequest, NextResponse } from 'next/server'
import acceptLanguage from 'accept-language'
import { 
  defaultLanguage, 
  languages, 
  cookieName, 
  headerName,
  isDefaultLanguage,
  extractLanguageFromPath,
  type Language 
} from './lib/i18n/settings'

acceptLanguage.languages(languages as any)

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|assets|favicon.ico|sw.js|site.webmanifest).*)']
}

export function middleware(req: NextRequest) {
  const pathname = req.nextUrl.pathname
  
  // Skip middleware for special files
  if (pathname.includes('icon') || pathname.includes('chrome')) {
    return NextResponse.next()
  }

  // Extract language from path
  const lngInPath = extractLanguageFromPath(pathname)
  
  // Determine the current language
  let currentLng: Language = defaultLanguage
  
  if (lngInPath) {
    // If language is in path, use it (this takes priority)
    currentLng = lngInPath
  } else {
    // Only check cookie/headers if no language in path
    const cookieLng = req.cookies.get(cookieName)?.value as Language
    
    // Validate cookie value is a valid language
    if (cookieLng && languages.includes(cookieLng)) {
      currentLng = cookieLng
    } else {
      // Fall back to Accept-Language header
      const acceptLng = req.headers.get('Accept-Language')
      const detectedLng = acceptLanguage.get(acceptLng) || defaultLanguage
      currentLng = detectedLng as Language
    }
  }
  
  // Prepare headers with current language
  const headers = new Headers(req.headers)
  headers.set(headerName, currentLng)
  
  // Create response
  let response: NextResponse
  
  // Handle URL rewriting for default language
  if (!lngInPath && isDefaultLanguage(currentLng)) {
    // Rewrite URLs without language prefix to /en/...
    const rewriteUrl = new URL(`/${defaultLanguage}${pathname}${req.nextUrl.search}`, req.url)
    response = NextResponse.rewrite(rewriteUrl, { headers })
  } 
  // Redirect non-default languages without prefix to include prefix
  else if (!lngInPath && !isDefaultLanguage(currentLng)) {
    return NextResponse.redirect(
      new URL(`/${currentLng}${pathname}${req.nextUrl.search}`, req.url)
    )
  }
  // Redirect if default language is explicitly in the path (e.g., /en/blog -> /blog)
  else if (lngInPath && isDefaultLanguage(lngInPath)) {
    const newPath = pathname.replace(`/${lngInPath}`, '') || '/'
    return NextResponse.redirect(
      new URL(`${newPath}${req.nextUrl.search}`, req.url)
    )
  } 
  // Pass through for non-default languages with prefix
  else {
    response = NextResponse.next({ headers })
  }
  
  // Set cookie for language persistence (update to match current language)
  response.cookies.set(cookieName, currentLng, {
    sameSite: 'strict',
    path: '/',
    maxAge: 60 * 60 * 24 * 365 // 1 year
  })
  
  return response
}
```

## Step 5: Initialize i18next

Create the i18next configuration:

**File: `lib/i18n/i18next.ts`**

```typescript
import i18next from 'i18next'
import LanguageDetector from 'i18next-browser-languagedetector'
import resourcesToBackend from 'i18next-resources-to-backend'
import { initReactI18next } from 'react-i18next/initReactI18next'
import { defaultLanguage, languages, defaultNS } from './settings'

const runsOnServerSide = typeof window === 'undefined'

i18next
  .use(initReactI18next)
  .use(LanguageDetector)
  .use(
    resourcesToBackend(
      (language: string, namespace: string) => 
        import(`./locales/${language}/${namespace}.json`)
    )
  )
  .init({
    supportedLngs: languages,
    fallbackLng: defaultLanguage,
    lng: undefined,
    fallbackNS: defaultNS,
    defaultNS,
    ns: [defaultNS],
    returnNull: false,
    detection: {
      order: ['path', 'htmlTag', 'cookie', 'navigator']
    },
    interpolation: {
      escapeValue: false
    },
    preload: runsOnServerSide ? languages : []
  })

export default i18next
```

## Step 6: Create Server-Side Translation Helper

This helper will be used in Server Components:

**File: `lib/i18n/index.ts`**

```typescript
import i18next from './i18next'
import { headerName, defaultLanguage, type Language, defaultNS } from './settings'
import { headers } from 'next/headers'

export async function getT(ns?: string | string[], options?: { keyPrefix?: string }) {
  const headerList = await headers()
  const lng = headerList.get(headerName) as Language || defaultLanguage

  if (lng && i18next.resolvedLanguage !== lng) {
    await i18next.changeLanguage(lng)
  }

  const namespaces = ns ? (Array.isArray(ns) ? ns : [ns]) : [defaultNS]
  
  for (const namespace of namespaces) {
    if (!i18next.hasLoadedNamespace(namespace)) {
      await i18next.loadNamespaces(namespace)
    }
  }

  return {
    t: i18next.getFixedT(
      lng ?? i18next.resolvedLanguage, 
      Array.isArray(ns) ? ns[0] : ns, 
      options?.keyPrefix
    ),
    i18n: i18next,
    lng
  }
}
```

## Step 7: Create Client-Side Translation Hook

For Client Components, we need a custom hook:

**File: `lib/i18n/client.ts`**

```typescript
'use client'

import i18next from './i18next'
import { useParams, usePathname } from 'next/navigation'
import { useEffect, useState } from 'react'
import { useTranslation } from 'react-i18next'
import { extractLanguageFromPath, defaultLanguage, type Language } from './settings'

export function useT(ns?: string | string[], options?: { keyPrefix?: string }) {
  const pathname = usePathname()
  const params = useParams()
  
  // Extract language from path or use default
  const lng = extractLanguageFromPath(pathname) || 
             (params?.lng as Language) || 
             defaultLanguage

  const [activeLng, setActiveLng] = useState(i18next.resolvedLanguage)
  
  useEffect(() => {
    if (activeLng === i18next.resolvedLanguage) return
    setActiveLng(i18next.resolvedLanguage)
  }, [activeLng])

  useEffect(() => {
    if (!lng || i18next.resolvedLanguage === lng) return
    i18next.changeLanguage(lng)
  }, [lng])

  const { t, i18n, ready } = useTranslation(ns, options)

  return { t, i18n, ready, lng }
}
```

## Step 8: Setup App Router Structure

Now let's create our app structure with a standard `[lng]` folder:

**File: `app/[lng]/layout.tsx`**

```typescript
import { languages } from '@/lib/i18n/settings'
import { getT } from '@/lib/i18n'
import { ReactNode } from 'react'
import type { Language } from '@/lib/i18n/settings'

interface Props {
  children: ReactNode
  params: Promise<{ lng: Language }>
}

export async function generateStaticParams() {
  return languages.map((lng) => ({ lng }))
}

export async function generateMetadata({ params }: Props) {
  const { lng } = await params
  const { t } = await getT('common')
  
  return {
    title: t('site.title'),
    description: t('site.description'),
  }
}

export default async function RootLayout({ 
  children,
  params 
}: Props) {
  const { lng } = await params
  
  return (
    <html lang={lng}>
      <body>{children}</body>
    </html>
  )
}
```

## Step 9: Create Your First Page

Let's create a home page that uses translations:

**File: `app/[lng]/page.tsx`**

```typescript
import { getT } from '@/lib/i18n'
import Link from 'next/link'
import { getLocalizedPath } from '@/lib/i18n/settings'

export default async function HomePage() {
  const { t, lng } = await getT('home')
  const { t: tCommon } = await getT('common')

  return (
    <main className="container mx-auto p-8">
      <h1 className="text-4xl font-bold mb-4">{t('welcome')}</h1>
      <p className="mb-8">{t('description')}</p>
      
      <section className="mb-8">
        <h2 className="text-2xl font-semibold mb-4">{t('features.title')}</h2>
        <ul className="list-disc list-inside space-y-2">
          <li>{t('features.fast')}</li>
          <li>{t('features.secure')}</li>
          <li>{t('features.scalable')}</li>
        </ul>
      </section>
      
      <nav className="space-x-4">
        <Link 
          href={getLocalizedPath('/about', lng)}
          className="text-blue-600 hover:underline"
        >
          {tCommon('nav.about')}
        </Link>
        <Link 
          href={getLocalizedPath('/contact', lng)}
          className="text-blue-600 hover:underline"
        >
          {tCommon('nav.contact')}
        </Link>
      </nav>
    </main>
  )
}
```

**Example for catch-all routes:**

If you have dynamic pages with catch-all routes, you can create them like this:

**File: `app/[lng]/[[...slug]]/page.tsx`**

```typescript
import { getT } from '@/lib/i18n'
import { notFound } from 'next/navigation'

interface Props {
  params: Promise<{ 
    lng: string
    slug?: string[] 
  }>
}

export default async function DynamicPage({ params }: Props) {
  const { slug } = await params
  const { t } = await getT('common')
  
  // Handle your dynamic routing logic here
  const path = slug?.join('/') || 'home'
  
  // Example: fetch page content based on slug
  // const pageContent = await getPageContent(path)
  // if (!pageContent) notFound()
  
  return (
    <main className="container mx-auto p-8">
      <h1 className="text-3xl font-bold mb-4">
        {t('site.title')}
      </h1>
      <p>Current path: /{path}</p>
    </main>
  )
}
```

## Step 10: Add a Language Switcher

Create a language switcher component:

**File: `components/LanguageSwitcher.tsx`**

```typescript
'use client'

import { usePathname, useRouter } from 'next/navigation'
import { languages, isDefaultLanguage, extractLanguageFromPath, cookieName } from '@/lib/i18n/settings'
import { useT } from '@/lib/i18n/client'

export function LanguageSwitcher() {
  const pathname = usePathname()
  const router = useRouter()
  const { lng } = useT()

  const handleLanguageChange = (newLng: string) => {
    const currentLng = extractLanguageFromPath(pathname)
    let newPath = pathname

    // Remove current language prefix if it exists
    if (currentLng) {
      newPath = pathname.replace(`/${currentLng}`, '') || '/'
    }

    // Add new language prefix if not default
    if (!isDefaultLanguage(newLng)) {
      newPath = `/${newLng}${newPath}`
    }

    // Update the cookie to persist language selection
    document.cookie = `${cookieName}=${newLng};path=/;max-age=31536000;SameSite=Strict`
    
    // Force a hard navigation to ensure middleware runs
    router.push(newPath)
    router.refresh()
  }

  return (
    <select 
      value={lng} 
      onChange={(e) => handleLanguageChange(e.target.value)}
      className="px-3 py-1 border rounded"
    >
      {languages.map((lang) => (
        <option key={lang} value={lang}>
          {lang.toUpperCase()}
        </option>
      ))}
    </select>
  )
}
```

Add it to your layout:

```typescript
// In app/[lng]/layout.tsx
import { LanguageSwitcher } from '@/components/LanguageSwitcher'
import { languages } from '@/lib/i18n/settings'
import { getT } from '@/lib/i18n'
import { ReactNode } from 'react'
import type { Language } from '@/lib/i18n/settings'

interface Props {
  children: ReactNode
  params: Promise<{ lng: Language }>
}

export async function generateStaticParams() {
  return languages.map((lng) => ({ lng }))
}

export default async function RootLayout({ children, params }: Props) {
  const { lng } = await params
  
  return (
    <html lang={lng}>
      <body>
        <header className="p-4 border-b">
          <LanguageSwitcher />
        </header>
        {children}
      </body>
    </html>
  )
}
```

## Step 11: Client Component Example

Here's how to use translations in a Client Component:

**File: `app/[lng]/interactive/page.tsx`**

```typescript
'use client'

import { useT } from '@/lib/i18n/client'
import { useState } from 'react'

export default function InteractivePage() {
  const { t } = useT('home')
  const [count, setCount] = useState(0)

  return (
    <main className="container mx-auto p-8">
      <h1 className="text-2xl font-bold mb-4">{t('welcome')}</h1>
      
      <div className="space-x-2">
        <button 
          onClick={() => setCount(count - 1)}
          className="px-4 py-2 bg-blue-500 text-white rounded"
        >
          -
        </button>
        <span className="mx-4">Count: {count}</span>
        <button 
          onClick={() => setCount(count + 1)}
          className="px-4 py-2 bg-blue-500 text-white rounded"
        >
          +
        </button>
      </div>
    </main>
  )
}
```

## Step 12: Add Type Safety (Advanced)

For full type safety, create a script to generate types from your translation files:

**File: `scripts/generate-types.ts`**

```typescript
import fs from 'fs'
import path from 'path'
import { languages } from '../lib/i18n/settings'

function getTranslationKeys(obj: any, prefix = ''): string[] {
  const keys: string[] = []
  
  for (const key in obj) {
    const fullKey = prefix ? `${prefix}.${key}` : key
    
    if (typeof obj[key] === 'object' && obj[key] !== null) {
      keys.push(...getTranslationKeys(obj[key], fullKey))
    } else {
      keys.push(fullKey)
    }
  }
  
  return keys
}

function generateTypes() {
  const localesDir = path.join(process.cwd(), 'lib/i18n/locales')
  const typesFile = path.join(process.cwd(), 'lib/i18n/types.ts')
  
  // Use the first language as reference for structure
  const refLang = languages[0]
  const refLangDir = path.join(localesDir, refLang)
  
  const namespaces: Record<string, any> = {}
  
  // Read all JSON files in the reference language directory
  const files = fs.readdirSync(refLangDir)
  
  files.forEach(file => {
    if (file.endsWith('.json')) {
      const namespace = file.replace('.json', '')
      const content = JSON.parse(
        fs.readFileSync(path.join(refLangDir, file), 'utf-8')
      )
      namespaces[namespace] = content
    }
  })
  
  // Generate TypeScript definitions
  let output = `// This file is auto-generated. Do not edit manually.\n\n`
  
  // Generate namespace interfaces
  Object.entries(namespaces).forEach(([namespace, content]) => {
    output += `export interface ${namespace.charAt(0).toUpperCase() + namespace.slice(1)}Namespace {\n`
    output += generateInterfaceContent(content, 2)
    output += `}\n\n`
  })
  
  // Generate Resources type
  output += `export interface Resources {\n`
  Object.keys(namespaces).forEach(namespace => {
    const interfaceName = namespace.charAt(0).toUpperCase() + namespace.slice(1)
    output += `  "${namespace}": ${interfaceName}Namespace\n`
  })
  output += `}\n\n`
  
  // Generate union types for keys
  Object.entries(namespaces).forEach(([namespace, content]) => {
    const keys = getTranslationKeys(content)
    const interfaceName = namespace.charAt(0).toUpperCase() + namespace.slice(1)
    output += `export type ${interfaceName}Keys = ${keys.map(k => `"${k}"`).join(' | ') || 'never'}\n\n`
  })
  
  fs.writeFileSync(typesFile, output)
  console.log('✅ Translation types generated successfully!')
}

function generateInterfaceContent(obj: any, indent: number): string {
  let content = ''
  const spacing = ' '.repeat(indent)
  
  for (const key in obj) {
    if (typeof obj[key] === 'object' && obj[key] !== null) {
      content += `${spacing}${key}: {\n`
      content += generateInterfaceContent(obj[key], indent + 2)
      content += `${spacing}}\n`
    } else {
      content += `${spacing}${key}: string\n`
    }
  }
  
  return content
}

generateTypes()
```

Add the script to your package.json:

```json
{
  "scripts": {
    "i18n:types": "tsx scripts/generate-types.ts",
    "dev": "next dev",
    "build": "npm run i18n:types && next build"
  }
}
```

Then update your helpers to use the generated types:

**File: `lib/i18n/index.ts` (with types)**

```typescript
import i18next from './i18next'
import { headerName, defaultLanguage, type Language, defaultNS } from './settings'
import { headers } from 'next/headers'
import type { Resources } from './types'
import type { Namespace } from 'i18next'

type KeysOfNamespace<NS extends keyof Resources> = keyof Resources[NS]

export async function getT<NS extends keyof Resources = 'common'>(
  ns?: NS | NS[],
  options?: { keyPrefix?: string }
) {
  const headerList = await headers()
  const lng = headerList.get(headerName) as Language || defaultLanguage

  if (lng && i18next.resolvedLanguage !== lng) {
    await i18next.changeLanguage(lng)
  }

  const namespaces = ns ? (Array.isArray(ns) ? ns : [ns]) : [defaultNS]
  
  for (const namespace of namespaces) {
    if (!i18next.hasLoadedNamespace(namespace)) {
      await i18next.loadNamespaces(namespace as Namespace)
    }
  }

  // Use getFixedT with proper typing
  const namespace = Array.isArray(ns) ? ns[0] : (ns || defaultNS)
  const t = i18next.getFixedT(lng, namespace as Namespace, options?.keyPrefix as any)

  return {
    t: t as (key: string, options?: any) => string,
    i18n: i18next,
    lng
  }
}
```

## Step 13: Configure i18next Module Declaration

Add type declarations for i18next:

**File: `lib/i18n/i18next.ts` (updated with types)**

```typescript
import i18next from 'i18next'
import LanguageDetector from 'i18next-browser-languagedetector'
import resourcesToBackend from 'i18next-resources-to-backend'
import { initReactI18next } from 'react-i18next/initReactI18next'
import { defaultLanguage, languages, defaultNS } from './settings'

// Import this after running npm run i18n:types
// import type { Resources } from './types'

// Add this module declaration after you have generated types
/*
declare module 'i18next' {
  interface CustomTypeOptions {
    defaultNS: typeof defaultNS
    resources: Resources
    returnNull: false
  }
}
*/

const runsOnServerSide = typeof window === 'undefined'

i18next
  .use(initReactI18next)
  .use(LanguageDetector)
  .use(
    resourcesToBackend(
      (language: string, namespace: string) => 
        import(`./locales/${language}/${namespace}.json`)
    )
  )
  .init({
    supportedLngs: languages,
    fallbackLng: defaultLanguage,
    lng: undefined,
    fallbackNS: defaultNS,
    defaultNS,
    ns: [defaultNS],
    returnNull: false,
    detection: {
      order: ['path', 'htmlTag', 'cookie', 'navigator']
    },
    interpolation: {
      escapeValue: false
    },
    preload: runsOnServerSide ? languages : []
  })

export default i18next
```

**Note:** Uncomment the module declaration after you've generated the types file by running `npm run i18n:types`.

## Step 14: Add More Translation Files

As your app grows, add more translation namespaces:

**File: `lib/i18n/locales/en/auth.json`**

```json
{
  "login": {
    "title": "Sign In",
    "email": "Email Address",
    "password": "Password",
    "submit": "Sign In",
    "errors": {
      "invalid": "Invalid email or password"
    }
  },
  "signup": {
    "title": "Create Account",
    "email": "Email Address",
    "password": "Password",
    "confirmPassword": "Confirm Password",
    "submit": "Sign Up"
  }
}
```

Use them in your components:

```typescript
// In a server component
const { t } = await getT('auth')
console.log(t('login.title')) // "Sign In"

// In a client component
const { t } = useT('auth')
console.log(t('signup.title')) // "Create Account"
```

## Alternative: Fully Type-Safe Version (Advanced)

If you want full type safety with autocomplete for translation keys, here's an enhanced version:

**File: `lib/i18n/typed-helpers.ts`**

```typescript
import i18next from './i18next'
import { headerName, defaultLanguage, type Language, defaultNS } from './settings'
import { headers } from 'next/headers'
import { useTranslation } from 'react-i18next'
import { useParams, usePathname } from 'next/navigation'
import { useEffect, useState } from 'react'
import { extractLanguageFromPath } from './settings'
import type { Resources } from './types'

// Type-safe translation function type
type TypedTFunction<NS extends keyof Resources> = {
  <K extends keyof Resources[NS]>(
    key: K,
    options?: any
  ): string
  <K extends keyof Resources[NS]>(
    key: K[],
    options?: any
  ): string
}

// Server-side helper with full type safety
export async function getTypedT<NS extends keyof Resources = 'common'>(
  ns: NS = 'common' as NS
): Promise<{
  t: TypedTFunction<NS>
  i18n: typeof i18next
  lng: Language
}> {
  const headerList = await headers()
  const lng = headerList.get(headerName) as Language || defaultLanguage

  if (lng && i18next.resolvedLanguage !== lng) {
    await i18next.changeLanguage(lng)
  }

  if (!i18next.hasLoadedNamespace(ns as string)) {
    await i18next.loadNamespaces(ns as string)
  }

  const t = i18next.getFixedT(lng, ns as string)

  return {
    t: t as TypedTFunction<NS>,
    i18n: i18next,
    lng
  }
}

// Client-side hook with full type safety
export function useTypedT<NS extends keyof Resources = 'common'>(
  ns: NS = 'common' as NS
): {
  t: TypedTFunction<NS>
  i18n: typeof i18next
  ready: boolean
  lng: Language
} {
  const pathname = usePathname()
  const params = useParams()
  
  const lng = extractLanguageFromPath(pathname) || 
             (params?.lng as Language) || 
             defaultLanguage

  const [activeLng, setActiveLng] = useState(i18next.resolvedLanguage)
  
  useEffect(() => {
    if (activeLng === i18next.resolvedLanguage) return
    setActiveLng(i18next.resolvedLanguage)
  }, [activeLng])

  useEffect(() => {
    if (!lng || i18next.resolvedLanguage === lng) return
    i18next.changeLanguage(lng)
  }, [lng])

  const { t, i18n, ready } = useTranslation(ns as string)

  return {
    t: t as TypedTFunction<NS>,
    i18n,
    ready,
    lng
  }
}
```

Then use these typed helpers for full autocomplete:

```typescript
// Server component with autocomplete
import { getTypedT } from '@/lib/i18n/typed-helpers'

export default async function Page() {
  const { t } = await getTypedT('home')
  
  return <h1>{t('welcome')}</h1> // ✅ Autocomplete works!
}

// Client component with autocomplete
'use client'
import { useTypedT } from '@/lib/i18n/typed-helpers'

export default function ClientPage() {
  const { t } = useTypedT('auth')
  
  return <h1>{t('login.title')}</h1> // ✅ Autocomplete works!
}
```

1. **Test default language at root:**
   - Navigate to `http://localhost:3000` - Should show English content
   - Navigate to `http://localhost:3000/about` - Should show English about page

2. **Test other languages with prefix:**
   - Navigate to `http://localhost:3000/de` - Should show German content
   - Navigate to `http://localhost:3000/de/about` - Should show German about page

3. **Test automatic redirects:**
   - Navigate to `http://localhost:3000/en/about` - Should redirect to `/about`
   - Change language switcher to German - Should redirect to `/de/...`

## Best Practices

1. **Organize translations by feature**: Create separate JSON files for different features (auth, dashboard, etc.)

2. **Use nested structures**: Group related translations together for better organization

3. **Keep keys consistent**: Use the same key structure across all languages

4. **Generate types regularly**: Run `npm run i18n:types` whenever you update translations

5. **Use translation keys that make sense**: Instead of `key1`, use descriptive keys like `auth.login.title`

## Troubleshooting

**Issue: Translations not loading**
- Check that your translation files are valid JSON
- Ensure the namespace is correctly specified in `getT()` or `useT()`

**Issue: Wrong language detected**
- Check browser language settings
- Clear cookies to reset language preference

**Issue: TypeScript errors**
- Run `npm run i18n:types` to regenerate types
- Ensure all languages have the same key structure

## Conclusion

You now have a fully functional, type-safe internationalization setup for Next.js 15! This setup provides:

- ✅ Clean URLs with default language at root
- ✅ Automatic language detection
- ✅ Type-safe translations
- ✅ Server and client component support
- ✅ Organized translation structure
- ✅ Great developer experience

Next steps could include:
- Adding more languages
- Implementing locale-specific date/number formatting
- Adding RTL language support
- Setting up translation management tools
