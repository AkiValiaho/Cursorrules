# Cursor Rules Repository

A comprehensive collection of Cursor IDE rules that enforce best practices, coding standards, and structured workflows for software development.

## Overview

This repository contains a set of `.mdc` (Markdown Cursor) rule files that configure Cursor IDE's AI assistant behavior. These rules enforce disciplined development practices including test-driven development, atomic task planning, mutation testing, and structured planning workflows.

## Features

### Core Development Practices

- **Test-Driven Development (TDD)**: Enforces Red-Green-Refactor cycle with atomic test steps and user verification
- **Atomic Task Planning**: Breaks down all work into the smallest possible tasks executed sequentially
- **Mutation Testing**: Ensures test suite quality by requiring 100% mutant kill rate
- **Plan vs Act Modes**: Separates planning from execution with explicit user approval gates

### Project Management

- **Memory Bank System**: Maintains concise project documentation for context continuity across sessions
- **Core Files Documentation**: Automatically documents core source files for easy navigation
- **WSL Preference**: Enforces use of WSL instead of PowerShell for development

### Development Workflow

- **Differential Diagnosis**: Requires analysis before bug fixes
- **Minimal Changes**: One major change at a time with testing between steps
- **System Architecture Tracking**: Maintains architecture documentation to prevent redundant functionality

## Repository Structure

```
Cursorrules/
├── rules/
│   ├── rules.md                          # Core project rules
│   ├── atomic-task-planning.mdc          # Atomic task breakdown rules
│   ├── core-operation-modes.mdc          # Plan vs Act mode rules
│   ├── core-files-documentation.mdc      # Core files documentation rules
│   ├── cursor-rules-location.mdc         # Rules placement standards
│   ├── memory-bank-system.mdc            # Memory bank protocol
│   ├── mutation-testing.mdc              # Mutation testing enforcement
│   └── test-driven-development.mdc       # TDD workflow rules
└── README.md                             # This file
```

## Installation

### For Cursor IDE

1. **Clone or copy this repository** to your workspace
2. **Create the Cursor rules directory** (if it doesn't exist):
   ```bash
   mkdir -p .cursor/rules
   ```
3. **Copy rule files** to the Cursor rules directory:
   ```bash
   cp rules/*.mdc .cursor/rules/
   cp rules/rules.md .cursor/rules/
   ```
4. **Restart Cursor IDE** to load the new rules

### Alternative: Direct Integration

If you want to use these rules in a specific project:

1. Create `.cursor/rules/` directory in your project root
2. Copy the `.mdc` files from this repository's `rules/` directory
3. Cursor will automatically detect and apply these rules

## Rule Files

### `rules.md`
Core project rules including:
- Mandatory test-driven development
- WSL usage requirement (personal preference)
- Differential diagnosis before bug fixes
- One change at a time principle

### `atomic-task-planning.mdc`
Enforces breaking down all work into atomic tasks:
- Tasks must be independently completable
- Execute one task at a time
- Present complete task list before starting
- No task is too small

### `core-operation-modes.mdc`
Defines two operation modes:
- **PLAN Mode**: Gather information, create plans, no code changes
- **ACT Mode**: Execute approved plans, make code changes
- Requires explicit user approval (`ACT` command) to transition

### `test-driven-development.mdc`
Enforces TDD workflow:
- Always start with tests
- Atomic test steps with user verification
- Full test coverage requirements
- Continuous testing on `src/` directory changes

### `mutation-testing.mdc`
Requires mutation testing to ensure test quality:
- Run mutation tests after implementation
- Kill all surviving mutants (100% kill rate)
- Analyze survivors and add missing tests
- Integration with TDD workflow

### `memory-bank-system.mdc`
Maintains project documentation:
- Read all memory bank files at session start
- Update documentation after changes
- Keep documentation concise and current
- Required files: projectbrief.md, productContext.md, activeContext.md, etc.

### `core-files-documentation.mdc`
Automatically documents core source files:
- Updates `memory-bank/coreFiles.md` when files change
- Documents classes, methods, and important notes
- Keeps documentation under 20 lines per file

### `cursor-rules-location.mdc`
Standards for organizing Cursor rule files:
- Rules must be in `.cursor/rules/` directory
- Use kebab-case for filenames
- Always use `.mdc` extension

## Usage

Once installed, Cursor IDE will automatically apply these rules. The AI assistant will:

1. **Always start in PLAN mode** - creating detailed plans before making changes
2. **Require explicit approval** - waiting for `ACT` command before implementation
3. **Follow TDD** - writing tests before implementation code
4. **Break tasks atomically** - dividing work into smallest possible steps
5. **Run mutation tests** - ensuring test suite quality
6. **Maintain documentation** - updating memory bank and core files docs

### Example Workflow

```
User: "Add user authentication"

# Mode: PLAN

I'll break this into atomic tasks:
1. Create User model
2. Add password hashing method
3. Write test for login endpoint
4. Create login endpoint
5. Add authentication middleware
6. Write tests for protected routes

Type `ACT` to proceed with implementation.

User: "ACT"

# Mode: ACT

Starting with Task 1: Create User model...
[Implementation follows TDD with atomic steps]
```

## Customization

You can customize these rules by:

1. **Editing rule files**: Modify `.mdc` files to adjust behavior
2. **Selective application**: Copy only the rules you need
3. **Project-specific rules**: Add additional rules in `.cursor/rules/` for specific projects

## Requirements

- **Cursor IDE**: These rules are designed for Cursor IDE's AI assistant
- **WSL** (recommended): Rules enforce WSL usage over PowerShell
- **Testing frameworks**: TDD and mutation testing rules require appropriate testing tools (pytest, mutmut, Stryker, etc.)

## Contributing

To add or modify rules:

1. Create or edit `.mdc` files in the `rules/` directory
2. Follow the existing rule format with frontmatter metadata
3. Include examples and clear descriptions
4. Test rules in a Cursor IDE session

## License

This repository contains development workflow rules and best practices. Use and modify as needed for your projects.

## Notes

- Rules are enforced automatically when Cursor IDE loads them
- Some rules have dependencies on others (e.g., TDD depends on atomic task planning)
- Rules can be selectively applied by copying only needed files
- Memory bank system requires maintaining documentation files in your project

