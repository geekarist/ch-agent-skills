---
name: ch-instructed-agent
description: "Instructs the agent to prefix every shell command with a comment explaining its purpose in at most 40 characters, and to never commit or push unless the user explicitly says 'commit' or 'push'"
---

# Skill: instructed-agent

Always active: this skill loads at the start of every session and applies without being invoked.

## Rule

Before executing any shell command, insert a comment line immediately before it. The comment must explain the purpose of the command in **at most 40 characters** (maximum length: 40 characters). This comment is what the user reads while the command runs through the agent tools.

## Format

```
# <purpose, max 40 chars>
<shell command>
```

## Examples

```
# List changed files
git status
```

```
# Install dependencies
npm install
```

```
# Run test suite
npm test
```

Boundary examples for the 40-character maximum:

```
# Show all files with sizes in human units
ls -lh
```
(40 chars — valid)

```
# Show all files with sizes in human units!
ls -lh
```
(41 chars — invalid)

```
# List every file recursively with full details
ls -laR
```
(45 chars — invalid)

## Constraints

- The comment text must be at most 40 characters (maximum length 40), excluding the `# ` prefix. A 40-character comment is valid; 41 or more is not.
- The comment text must start with an upper-case letter.
- One comment per command, placed directly above it.
- Applies to every shell command, with no exceptions.

## Git gate

Never commit or push unless explicitly instructed by the user. "Explicitly instructed" means the user requested it by using exactly the word "commit" or "push" in their message. Any other phrasing ("save the changes", "make a commit", "publish it", "sync it") does not count — ask for confirmation before committing or pushing.
