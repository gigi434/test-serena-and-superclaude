# Task Completion Checklist

When completing any development task in this Next.js project, follow these steps:

## 1. Code Quality Checks

### Run ESLint
```bash
npm run lint
```
Fix any linting errors or warnings before considering the task complete.

### TypeScript Validation
The TypeScript compiler runs automatically during:
- Development server (`npm run dev`)
- Production build (`npm run build`)

Ensure no TypeScript errors are present.

## 2. Testing in Development

### Local Testing
1. Start the development server: `npm run dev`
2. Open http://localhost:3000 in your browser
3. Test the feature/fix thoroughly
4. Check browser console for any errors
5. Verify responsive design on different screen sizes

### Cross-Browser Testing
Test in multiple browsers if the change affects UI:
- Chrome/Edge
- Firefox
- Safari (if available)

## 3. Build Verification

### Production Build Test
```bash
npm run build
```
Ensure the build completes without errors. This also:
- Validates TypeScript types
- Checks for build-time errors
- Optimizes the application

## 4. Performance Considerations

### Check for:
- No unnecessary re-renders
- Proper use of Next.js Image component
- Lazy loading where appropriate
- Proper code splitting

## 5. Accessibility

### Verify:
- Proper semantic HTML
- Alt text for images
- Keyboard navigation works
- ARIA labels where needed

## 6. Documentation

### Update if needed:
- Code comments for complex logic
- README.md for new features
- Type definitions for new interfaces

## 7. Git Commit

### Before committing:
1. Review all changes: `git diff`
2. Stage appropriate files: `git add .`
3. Write clear commit message following conventional commits
4. Example: `feat: add user profile component`

## Summary Checklist
- [ ] ESLint passes (`npm run lint`)
- [ ] TypeScript compiles without errors
- [ ] Feature tested in development
- [ ] Production build successful (`npm run build`)
- [ ] Responsive design verified
- [ ] Accessibility checked
- [ ] Documentation updated if needed
- [ ] Clean git commit with descriptive message