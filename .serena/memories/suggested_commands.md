# Suggested Commands for SuperClaude Tutorial Project

## Development Commands

### Start Development Server
```bash
npm run dev
```
Starts the Next.js development server with Turbopack on http://localhost:3000. The page auto-updates as you edit files.

### Build for Production
```bash
npm run build
```
Creates an optimized production build of the application.

### Start Production Server
```bash
npm run start
```
Runs the built application in production mode.

### Run Linter
```bash
npm run lint
```
Runs ESLint to check for code quality issues and Next.js specific rules.

## Installation Commands

### Install Dependencies
```bash
npm install
```
Installs all project dependencies defined in package.json.

### Alternative Package Managers
You can also use:
- `yarn install` and `yarn dev`
- `pnpm install` and `pnpm dev`
- `bun install` and `bun dev`

## System Utilities (Linux)

### Navigation
- `cd [directory]` - Change directory
- `ls -la` - List all files with details
- `pwd` - Print working directory

### File Operations
- `cat [file]` - Display file contents
- `grep [pattern] [file]` - Search for patterns
- `find . -name "[pattern]"` - Find files by name

### Git Commands
- `git status` - Check repository status
- `git add .` - Stage all changes
- `git commit -m "[message]"` - Commit changes
- `git push` - Push to remote repository

### Process Management
- `ps aux` - List all processes
- `kill [PID]` - Terminate a process
- `lsof -i :3000` - Check what's using port 3000