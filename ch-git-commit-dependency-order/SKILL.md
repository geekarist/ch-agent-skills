---
name: ch-git-commit-dependency-order
description: Analyze changed files in a Git commit and order them from most independent to most dependent based on file relationships and build dependencies
---

# Git Commit Dependency Order

Analyze changed files in a Git commit and order them from most independent to most dependent based on file relationships and build dependencies.

## When to Load

LOAD when the user:
- Asks to see changed files in a commit ordered by dependency
- Requests dependency analysis of commit changes
- Wants to understand the build/dependency order of files in a commit

## Behavior

When activated, analyze the most recent commit (or a specified commit) and:

1. Identify all changed files (added, modified, deleted)
2. Categorize files by type and role
3. Build a dependency graph based on:
   - **Build system**: `package.json` → `package-lock.json`, `tsconfig.json`, `webpack.config.js` → `js/src/` → `js/dist/`
   - **CiviCRM extension**: `info.xml` (foundation) → `xml/Menu/` → `CRM/*/Page/*.php` → `templates/`
   - **Configuration**: `.gitignore`, `composer.json` → `vendor/`
   - **Source vs Generated**: Source files are independent; compiled/minified/transpiled files are dependent
4. Output the ordered list with brief rationale

## Dependency Rules

### Universal (All Projects)

| File Type | Depends On |
|-----------|------------|
| `.gitignore` | Nothing |
| `package.json` | Nothing |
| `package-lock.json` | `package.json` |
| `composer.json` | Nothing |
| `composer.lock` | `composer.json` |
| `tsconfig.json` | `package.json` |
| `webpack.config.js` | `package.json` |
| `js/src/*.ts` | `package.json`, `tsconfig.json`, `webpack.config.js` |
| `js/src/*.tsx` | `package.json`, `tsconfig.json`, `webpack.config.js` |
| `js/dist/*.js` | Source files + build config |
| `*.min.js` | Source files |
| `*.min.css` | Source files |

### CiviCRM Extension Specific

| File Type | Depends On |
|-----------|------------|
| `info.xml` | Nothing (extension foundation) |
| `*.civix.php` | `info.xml` |
| `xml/Menu/*.xml` | `info.xml` |
| `CRM/*/Page/*.php` | `info.xml` |
| `templates/CRM/*/*.tpl` | Corresponding PHP class |
| `CRM/*/Upgrade/*.php` | `info.xml` |
| `settings/*.setting.php` | `info.xml` |

### PHP Framework Specific

| File Type | Depends On |
|-----------|------------|
| `config/*.php` | Framework core |
| `routes/*.php` | Framework core |
| `app/Models/*.php` | Framework core, config |
| `app/Controllers/*.php` | Models, config |
| `resources/views/*.blade.php` | Controllers |

## Output Format

List files one per line with numbering. For multi-line outputs, group by dependency level with headers:

```
### Foundation (Independent)
1. .gitignore
2. ext/noas-reach/info.xml

### Configuration Layer
3. ext/noas-reach/package.json
4. ext/noas-reach/xml/Menu/noas_reach.xml

### Build Configuration
5. ext/noas-reach/package-lock.json
6. ext/noas-reach/tsconfig.json
7. ext/noas-reach/webpack.config.js

### Source Code
8. ext/noas-reach/CRM/NoasReach/Page/HelloWorld.php
9. ext/noas-reach/js/src/HelloWorld.tsx

### Templates & Assets
10. ext/noas-reach/templates/CRM/NoasReach/Page/HelloWorld.tpl
```

## Commands to Use

```bash
# Get changed files in last commit
git show --name-only --format="" HEAD

# Get changed files in specific commit
git show --name-only --format="" <commit-hash>

# Get file status (for staged/unstaged)
git status --short
```

## Implementation Steps

1. **Get the commit**: Use `git show --name-only --format="" <commit>` to list changed files
2. **Categorize files**: Group by type (config, source, generated, etc.)
3. **Build dependency graph**: Apply the rules above to determine relationships
4. **Topological sort**: Order files so dependencies come after the things they depend on
5. **Output**: Present the ordered list

## Example Patterns

### React + Webpack Project
```
1. package.json
2. tsconfig.json
3. webpack.config.js
4. package-lock.json
5. src/components/Button.tsx
6. src/App.tsx
7. dist/bundle.js
```

### CiviCRM Extension
```
1. info.xml
2. xml/Menu/my_extension.xml
3. CRM/MyExt/Page/MyPage.php
4. templates/CRM/MyExt/Page/MyPage.tpl
5. js/src/MyComponent.tsx
6. js/dist/my-component.js
```

### Laravel Project
```
1. composer.json
2. config/app.php
3. app/Models/User.php
4. app/Http/Controllers/UserController.php
5. routes/web.php
6. resources/views/user/index.blade.php
7. composer.lock
8. vendor/...
```

## Edge Cases

- **Deleted files**: Include in the list but note they are deletions
- **Renamed files**: Treat as deletion + addition
- **Multiple commits**: If user asks about a range, analyze each commit separately or aggregate
- **No dependencies**: If all files are independent, note this
- **Circular dependencies**: Flag these as they may indicate a problem

## Assumptions

- Common build tools: npm, webpack, TypeScript, composer
- Common frameworks: CiviCRM, Laravel, Symfony
- File extensions indicate purpose (.tpl = template, .tsx = React, etc.)
- Generated files are in `dist/`, `build/`, `vendor/`, `node_modules/`

## When NOT to Load

- Simple git status queries without ordering
- Requests for raw commit diffs without analysis
- Non-Git related dependency questions
