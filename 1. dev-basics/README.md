# Developer Basics

## Overview

Master the essential tools and concepts every developer needs. This module covers development environment setup, command line, version control, networking fundamentals, and professional development practices.

**Time:** 10-12 hours

---

## Why Developer Basics Matter

**Essential foundation for all development:**
- ✅ Set up efficient development environment
- ✅ Navigate and control your computer via CLI
- ✅ Track changes with Git (industry standard)
- ✅ Understand how the web works (HTTP, DNS, APIs)
- ✅ Write professional documentation
- ✅ Use package managers effectively
- ✅ Follow best practices from day one

**Without these basics:**
- ❌ Inefficient workflow
- ❌ Can't collaborate with teams
- ❌ Don't understand how apps communicate
- ❌ Poor code organization
- ❌ Difficulty debugging issues

---

## Module Contents

### 1. Development Setup
- Operating system considerations
- Terminal/shell setup
- Basic developer tools
- Homebrew (macOS/Linux)

### 2. VS Code Setup ⭐ NEW
- Installation and configuration
- Essential extensions
- Keyboard shortcuts
- Productivity features
- Settings sync

### 3. Command Line Interface (CLI)
- Terminal basics
- Essential commands
- File navigation
- Process management
- Terminal productivity ⭐ NEW

### 4. Git & Version Control
- Git fundamentals
- Commits, branches, merging
- GitHub/GitLab
- Collaboration workflows
- Best practices

### 5. Markdown
- Markdown syntax
- Documentation writing
- README best practices ⭐ NEW

### 6. Computer Networks ⭐ EXPANDED
- How the web works
- HTTP/HTTPS protocols
- DNS and IP addresses
- Request/Response cycle
- Status codes
- APIs fundamentals

### 7. Package Managers ⭐ NEW
- npm, yarn, pnpm, bun comparison
- Installing and managing dependencies
- package.json explained
- Lock files

### 8. Environment Variables ⭐ NEW
- What are environment variables
- .env files
- Security best practices
- Managing secrets

---

## Learning Path

**Complete Beginner:**
1. Development Setup
2. VS Code Setup
3. Command Line Interface (CLI)
4. Git basics
5. Markdown
6. Computer Networks (fundamentals)
7. Practice exercises

**Have Some Experience:**
1. VS Code Setup (review extensions)
2. Git (advanced workflows)
3. Computer Networks (HTTP deep dive)
4. Package Managers
5. Environment Variables
6. Best Practices

---

## Prerequisites

**You need:**
- A computer (macOS, Windows, or Linux)
- Internet connection
- Willingness to learn!

**No programming experience required!**

---

## Tools You'll Install

- **Terminal/Shell**: Built-in (Terminal, iTerm2, Windows Terminal)
- **VS Code**: Code editor
- **Git**: Version control system
- **Node.js & npm**: JavaScript runtime and package manager
- **Homebrew** (macOS/Linux): Package manager

---

## Success Metrics

By the end of this module, you should be able to:

- [ ] Set up a professional development environment
- [ ] Navigate your computer using the command line
- [ ] Create Git repositories and make commits
- [ ] Use branches and merge code
- [ ] Push code to GitHub
- [ ] Write documentation in Markdown
- [ ] Understand HTTP requests and responses
- [ ] Explain how the web works
- [ ] Install packages with npm/yarn
- [ ] Use environment variables securely
- [ ] Configure VS Code with useful extensions

---

## Estimated Timeline

- **Development Setup:** 1 hour
- **VS Code Setup:** 1 hour
- **CLI Basics:** 2-3 hours
- **Git Fundamentals:** 3-4 hours
- **Markdown:** 1 hour
- **Computer Networks:** 2-3 hours
- **Package Managers:** 1 hour
- **Environment Variables:** 1 hour
- **Total:** 10-12 hours

---

## Common Pitfalls

### 1. Not Learning the Command Line

```bash
# ❌ Only using GUI applications
# You'll be slow and limited

# ✅ Learn CLI basics
cd projects
mkdir my-app
git init
```

### 2. Poor Git Commit Messages

```bash
# ❌ Bad commit messages
git commit -m "fix"
git commit -m "asdf"
git commit -m "changes"

# ✅ Good commit messages
git commit -m "Fix login button alignment on mobile"
git commit -m "Add email validation to signup form"
git commit -m "Refactor user authentication logic"
```

### 3. Committing Sensitive Data

```bash
# ❌ NEVER commit these files
.env
config/secrets.yml
api-keys.txt

# ✅ Add to .gitignore
echo ".env" >> .gitignore
git add .gitignore
git commit -m "Add .gitignore for environment variables"
```

### 4. Not Using .gitignore

```bash
# ❌ Committing everything
node_modules/     # 100,000+ files!
.DS_Store         # macOS junk
*.log             # Log files

# ✅ Create .gitignore
node_modules/
.DS_Store
*.log
.env
```

---

## Best Practices

### Git Workflow

```bash
# Always check status before committing
git status

# Stage specific files (not everything)
git add src/index.js src/styles.css

# Write meaningful commit messages
git commit -m "Add navigation menu with responsive design"

# Pull before pushing
git pull origin main
git push origin main
```

### VS Code Tips

**Essential shortcuts:**
- `Cmd/Ctrl + P` - Quick file open
- `Cmd/Ctrl + Shift + P` - Command palette
- `Cmd/Ctrl + /` - Toggle comment
- `Cmd/Ctrl + D` - Select next occurrence
- `Alt + Up/Down` - Move line up/down

### CLI Productivity

```bash
# Use tab completion
cd proj<TAB>  # Autocompletes to "projects"

# Use history
# Up arrow - previous command
# Ctrl + R - search history

# Use aliases
alias gs="git status"
alias gp="git push"
```

---

## Developer Mindset

**Good developers:**
- ✅ Read error messages carefully
- ✅ Search for solutions (Google, Stack Overflow)
- ✅ Break problems into smaller pieces
- ✅ Write clear documentation
- ✅ Use version control for everything
- ✅ Keep learning new tools and techniques

**Avoid:**
- ❌ Ignoring errors and hoping they go away
- ❌ Giving up without searching for solutions
- ❌ Not reading documentation
- ❌ Working without version control
- ❌ Not asking for help when stuck

---

## Resources

### Learning
- [Git Documentation](https://git-scm.com/doc)
- [Command Line Crash Course](https://www.learnenough.com/command-line-tutorial)
- [Markdown Guide](https://www.markdownguide.org/)
- [How DNS Works](https://howdns.works/)

### Tools
- [VS Code](https://code.visualstudio.com/)
- [iTerm2](https://iterm2.com/) (macOS terminal)
- [Windows Terminal](https://aka.ms/terminal)
- [Oh My Zsh](https://ohmyz.sh/) (zsh framework)

### Practice
- [Learn Git Branching](https://learngitbranching.js.org/)
- [Command Line Challenge](https://cmdchallenge.com/)
- [Git Exercises](https://gitexercises.fracz.com/)

---

## Quick Reference

### Git Commands

```bash
# Initialize repository
git init

# Clone repository
git clone <url>

# Check status
git status

# Stage changes
git add <file>
git add .

# Commit
git commit -m "message"

# Push
git push origin main

# Pull
git pull origin main

# Create branch
git branch feature-name
git checkout feature-name
# Or in one command
git checkout -b feature-name

# Merge branch
git checkout main
git merge feature-name

# View history
git log
git log --oneline
```

### CLI Commands

```bash
# Navigation
pwd          # Print working directory
ls           # List files
cd <path>    # Change directory
cd ..        # Go up one level
cd ~         # Go to home directory

# File operations
touch <file>     # Create file
mkdir <dir>      # Create directory
cp <src> <dest>  # Copy
mv <src> <dest>  # Move/rename
rm <file>        # Remove file
rm -r <dir>      # Remove directory

# Viewing files
cat <file>       # Display entire file
less <file>      # Page through file
head <file>      # First 10 lines
tail <file>      # Last 10 lines
```

---

## Let's Get Started!

Begin with **Development Setup** to prepare your computer!

**Remember:** Every expert developer started exactly where you are now. Take your time, practice regularly, and don't be afraid to make mistakes—that's how you learn!

---

## Module Checklist

After completing this module, you should have:

- [ ] Terminal/shell configured and comfortable to use
- [ ] VS Code installed with essential extensions
- [ ] Git installed and configured with your name/email
- [ ] GitHub account created
- [ ] Successfully cloned a repository
- [ ] Made commits and pushed to GitHub
- [ ] Created a README.md file
- [ ] Understand HTTP requests and responses
- [ ] npm/Node.js installed
- [ ] Created a .gitignore file
- [ ] Used environment variables in a project

---

## Support

**Stuck?**
- Re-read the error message carefully
- Search Google: "[error message] + [technology]"
- Check Stack Overflow
- Ask in developer communities (Reddit, Discord)
- Review official documentation

**Remember:** Being stuck is part of learning. Every developer searches for solutions daily!
