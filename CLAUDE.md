# CLAUDE.md - AI Assistant Guide for C_CODE Repository

## Repository Overview

This is a C programming learning repository containing three console-based application projects developed in Visual Studio. The codebase demonstrates fundamental C programming concepts including game logic, data structures, and user interaction.

**Repository Type**: Educational C Programming Projects
**Language**: C (with Chinese comments)
**Development Environment**: Visual Studio (Windows)
**Last Updated**: 2025-11-23

## Codebase Structure

```
C_CODE/
├── .gitignore                    # Git ignore rules for build artifacts
├── 三子棋游戏/                   # Tic-Tac-Toe Game
│   ├── 三子棋游戏.sln            # Visual Studio solution
│   ├── x64/Debug/                # Build output directory
│   └── 三子棋游戏/
│       ├── test.c                # Main entry point and game loop
│       ├── game.c                # Game logic implementation
│       ├── game.h                # Game function declarations
│       └── *.vcxproj             # VS project files
│
├── 扫雷游戏（自力更生版）/       # Minesweeper Game
│   ├── 扫雷游戏（自力更生版）.sln
│   ├── x64/Debug/
│   └── 扫雷游戏（自力更生版）/
│       ├── test.c                # Main entry point
│       ├── game.c                # Minesweeper logic
│       ├── game.h                # Function declarations
│       └── *.vcxproj
│
└── 静态通讯录/                   # Static Contact Book
    ├── 通讯录实现.sln
    ├── Debug/
    └── 通讯录实现/
        ├── test.c                # Main menu and entry
        ├── contact.c             # Contact management implementation
        ├── contact.h             # Data structures and declarations
        └── *.vcxproj
```

## Project Descriptions

### 1. 三子棋游戏 (Tic-Tac-Toe Game)

**Purpose**: Interactive tic-tac-toe game with player vs computer
**Key Features**:
- 3x3 game board
- Player uses '*', Computer uses '#'
- Random computer moves
- Win detection (rows, columns, diagonals)
- Draw detection

**Files**:
- `test.c`: Menu system and game loop
- `game.c`: Board initialization, display, move validation, win checking
- `game.h`: Constants (ROW=3, COL=3) and function prototypes

### 2. 扫雷游戏（自力更生版） (Minesweeper Game)

**Purpose**: Classic minesweeper implementation
**Key Features**:
- 9x9 visible board with 10x10 internal board (borders)
- 10 randomly placed bombs
- Mine counting around each cell
- Reveal and flag mechanics

**Files**:
- `test.c`: Main game loop
- `game.c`: Board setup, bomb placement, game logic
- `game.h`: Constants (BOMB=10, ROW=9, COL=9, ROWS=10, COLS=10)

### 3. 静态通讯录 (Static Contact Book)

**Purpose**: Contact management system with array-based storage
**Key Features**:
- Static array storage (MAX=100 contacts)
- Add, delete, search, modify contacts
- Sort contacts by name (using qsort)
- Contact fields: name, age, sex, telephone, address

**Files**:
- `test.c`: Menu-driven interface
- `contact.c`: CRUD operations implementation
- `contact.h`: Data structures (PeoInfo, Contact) and constants

## Code Conventions and Patterns

### File Organization Pattern

All projects follow this consistent structure:

1. **test.c**: Contains `main()`, menu system, and top-level game/application loop
2. **game.c/contact.c**: Implementation of core functionality
3. **game.h/contact.h**: Header files with constants, structures, and function declarations

### Coding Style

**Preprocessor Directives**:
```c
#define _CRT_SECURE_NO_WARNINGS  // Always first line in .c files
#pragma once                     // Always first line in .h files
```

**Naming Conventions**:
- Functions: PascalCase (e.g., `InitBoard`, `DisplayBoard`, `AddContact`)
- Variables: camelCase or lowercase (e.g., `board`, `row`, `col`)
- Constants: UPPERCASE (e.g., `ROW`, `COL`, `MAX`)
- Struct types: PascalCase (e.g., `PeoInfo`, `Contact`)

**Common Patterns**:
- Use `assert(pc)` for pointer validation in contact management
- Initialize boards/data with memset or loops
- Menu-driven interface with do-while loops
- Switch statements for menu selection
- Random number generation: `srand((unsigned int)time(NULL))` in main

**Memory Management**:
- Static arrays (no dynamic allocation in current codebase)
- Array bounds: MAX=100 for contacts
- Board sizes defined as constants in headers

**Comments**:
- Written in Chinese
- Explain logic flow and sections
- Mark important checks and validations

### Common Function Patterns

**Initialization Functions**:
```c
void InitBoard(char board[ROW][COL], int row, int col);
void InitContact(Contact* pc);
```

**Display/Print Functions**:
```c
void DisplayBoard(char board[ROW][COL], int row, int col);
void ShowContact(Contact* pc);
```

**Input/Validation Functions**:
```c
void playermove(char board[ROW][COL], int row, int col);
void AddContact(Contact* pc);
```

**Search/Find Functions**:
```c
static int FindByName(Contact* pc, char name[]);  // Private helper
void SearchContact(Contact* pc);                  // Public interface
```

## Build and Development

### Visual Studio Build

**Configuration**: x64/Debug (primary)
**Build Artifacts**: Stored in project-specific x64/Debug or Debug directories

**Build Process**:
1. Open `.sln` file in Visual Studio
2. Select Debug configuration
3. Build Solution (Ctrl+Shift+B)
4. Run with debugging (F5) or without (Ctrl+F5)

### Git Workflow

**Ignored Files** (.gitignore):
- Build outputs: `*.exe`, `Debug/`, `x64/`
- Visual Studio files: `*.sln`, `*.vcxproj`, `*.filters`, `*.user`, `*.suo`, `.vs/`
- Database files: `*.db`, `*.ipch`
- Text files: `*.txt`

**Commit History Pattern**:
- Simple, descriptive messages in Chinese
- Example: "三子棋游戏代码", "扫雷游戏", "gitignore"

**Branch Naming**:
- Feature branches: `claude/claude-md-<session-id>`
- Always push to designated feature branch, never directly to main

## AI Assistant Guidelines

### When Working with This Codebase

1. **Language Awareness**:
   - Comments and user-facing text are in Chinese
   - Preserve Chinese comments when modifying code
   - Use Chinese for printf statements and user prompts
   - English is acceptable for technical discussions with developers

2. **Preserve Existing Patterns**:
   - Maintain the test.c/game.c/game.h structure
   - Follow PascalCase for functions
   - Keep `#define _CRT_SECURE_NO_WARNINGS` at top of .c files
   - Use `#pragma once` in headers

3. **Code Modifications**:
   - Always read existing files before proposing changes
   - Maintain consistency with existing code style
   - Keep solutions simple - this is educational code
   - Avoid over-engineering or adding unnecessary abstractions
   - Don't add features beyond what's requested

4. **Testing Considerations**:
   - Projects are console applications requiring user input
   - Test by running executables, not automated testing
   - Verify menu systems work correctly
   - Check edge cases (full boards, empty contacts, invalid input)

5. **Common Tasks**:

   **Adding New Features**:
   - Add function prototype to .h file
   - Implement in game.c/contact.c
   - Call from appropriate location in test.c
   - Follow existing naming conventions

   **Bug Fixes**:
   - Check array bounds carefully
   - Verify input validation
   - Test edge cases (empty, full, invalid coordinates)
   - Maintain Chinese error messages

   **Refactoring**:
   - Keep the three-file structure intact
   - Don't break existing functionality
   - Maintain backward compatibility
   - Preserve Chinese comments

6. **Do Not**:
   - Remove or modify Visual Studio project files (filtered by .gitignore)
   - Change the fundamental architecture (static arrays, console I/O)
   - Add external dependencies
   - Convert Chinese to English without explicit request
   - Create new documentation files unless requested

### File Reading Priority

When asked to work on a project:

1. Read the header file first (.h) to understand data structures
2. Read test.c to understand the program flow
3. Read implementation file (game.c/contact.c) for detailed logic
4. Check .gitignore for build artifact patterns

### Security Considerations

This is educational code with known limitations:
- Uses scanf without buffer overflow protection
- No input sanitization in some areas
- Static array sizes may overflow
- Random number generation is basic

When suggesting improvements, maintain the educational nature while addressing serious vulnerabilities if found.

### Git Operations

**Always**:
- Develop on the designated feature branch
- Use descriptive commit messages
- Push with: `git push -u origin <branch-name>`
- Verify branch name starts with 'claude/' and ends with session ID

**Never**:
- Push to main/master without permission
- Force push to main/master
- Modify git config
- Use --no-verify or skip hooks

## Quick Reference

### Project Characteristics

| Project | Main Focus | Key Data Structure | Complexity |
|---------|-----------|-------------------|------------|
| 三子棋游戏 | Game Logic | 2D char array | Low |
| 扫雷游戏 | Algorithm | 2D char arrays (dual) | Medium |
| 静态通讯录 | Data Management | Struct array | Medium |

### Common Commands

```bash
# Build (if using command line tools)
cl /Fe:program.exe test.c game.c

# Run
./program.exe

# Git operations
git status
git add .
git commit -m "descriptive message"
git push -u origin claude/claude-md-<session-id>
```

### Key Constants by Project

**Tic-Tac-Toe**:
- ROW=3, COL=3
- Player='*', Computer='#', Empty=' '

**Minesweeper**:
- ROW=9, COL=9, ROWS=10, COLS=10, BOMB=10

**Contact Book**:
- MAX=100, MAX_NAME=20, MAX_SEX=10, MAX_TELE=12, MAX_ADDR=30

## Conclusion

This repository represents learning-focused C code with clear patterns and consistent structure. When working with this codebase, prioritize clarity, simplicity, and maintaining the educational nature of the projects. Always preserve the Chinese language elements and follow the established conventions.

For questions or clarifications about specific implementations, refer to the source files directly or ask the repository owner.
