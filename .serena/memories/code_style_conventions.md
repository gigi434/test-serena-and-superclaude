# Code Style and Conventions

## TypeScript Configuration
- **Strict Mode**: Enabled (`"strict": true`)
- **Target**: ES2017
- **Module System**: ESNext with bundler module resolution
- **JSX**: Preserve mode for Next.js
- **Path Aliases**: Use `@/*` to import from `src/*` directory

## Code Style Guidelines

### File Naming
- Components: PascalCase (e.g., `HomePage.tsx`, `UserProfile.tsx`)
- Utilities: camelCase (e.g., `formatDate.ts`, `apiClient.ts`)
- Pages: lowercase with hyphens for routes (Next.js app router convention)

### React/TypeScript Patterns
- Use function components with TypeScript interfaces/types
- Prefer named exports for components
- Use `Readonly<>` for immutable props
- Type React children as `React.ReactNode`

### Example Component Pattern
```tsx
import type { Metadata } from "next";

interface ComponentProps {
  children: React.ReactNode;
  title?: string;
}

export default function Component({ 
  children, 
  title 
}: Readonly<ComponentProps>) {
  return (
    <div>
      {title && <h1>{title}</h1>}
      {children}
    </div>
  );
}
```

### CSS/Styling
- Use Tailwind CSS utility classes
- Follow mobile-first responsive design (sm:, md:, lg:, etc.)
- Use CSS variables for fonts (--font-geist-sans, --font-geist-mono)
- Dark mode support with dark: prefix

### ESLint Rules
- Next.js Core Web Vitals rules enforced
- TypeScript ESLint rules applied
- Ensures performance best practices

### Import Organization
1. External library imports
2. Next.js specific imports
3. Local component imports
4. Style imports
5. Type imports (using `import type`)

### Best Practices
- Keep components focused and single-purpose
- Use semantic HTML elements
- Add proper alt texts for images
- Include rel="noopener noreferrer" for external links
- Use Next.js Image component for optimized loading
- Implement proper TypeScript types (avoid `any`)