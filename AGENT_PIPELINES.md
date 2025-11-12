# Agent Pipelines Documentation

Документация всех возможных схем работы агента, пайплайнов и последовательностей вызовов промтов в приложении Kilocode.

---

## 1. Main Conversation Pipeline (Основной пайплайн обработки сообщений)

**Описание:** Главный пайплайн обработки пользовательских запросов с построением системного промта и выполнением инструментов.

### ASCII Schema:

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER MESSAGE                             │
│                     "Add login feature"                          │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│              SYSTEM PROMPT ASSEMBLY                              │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 1. Capabilities Section                                  │   │
│  │ 2. Rules Section                                         │   │
│  │ 3. Modes Section                                         │   │
│  │ 4. Objective Section                                     │   │
│  │ 5. Tool Use Section                                      │   │
│  │ 6. Tool Use Guidelines Section                           │   │
│  │ 7. Custom Instructions Section (rules, AGENTS.md, etc.) │   │
│  │ 8. Tool Descriptions (all available tools)              │   │
│  └──────────────────────────────────────────────────────────┘   │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                  ENVIRONMENT DETAILS                             │
│  - Current working directory                                     │
│  - File tree (recursive list of all files)                       │
│  - Active terminals status                                       │
│  - System information (OS, shell, etc.)                          │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│              AI MODEL PROCESSING                                 │
│  (Claude Sonnet/Opus/Haiku or other configured model)            │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    TOOL USE DECISION                             │
│  AI decides which tool to use based on:                          │
│  - Task analysis                                                 │
│  - Available tools                                               │
│  - Current context                                               │
│  - Required parameters                                           │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
         ┌─────────────┴──────────────┐
         │                            │
         ▼                            ▼
┌──────────────────┐        ┌──────────────────┐
│  TOOL EXECUTION  │        │ ATTEMPT COMPLETION│
│   (see below)    │        │  "Task finished"  │
└────────┬─────────┘        └──────────────────┘
         │
         ▼
┌──────────────────────────┐
│   TOOL RESULT            │
│   (success/failure)      │
└────────┬─────────────────┘
         │
         ▼
┌──────────────────────────┐
│   USER CONFIRMATION      │
│   Tool result displayed  │
└────────┬─────────────────┘
         │
         └────────► (Back to AI MODEL PROCESSING for next step)
```

### Последовательность промтов:

1. **System Prompt** (собирается из секций)
   - `getCapabilitiesSection()` - описание возможностей
   - `getRulesSection()` - критические правила
   - `getModesSection()` - доступные режимы
   - `getObjectiveSection()` - методология выполнения
   - `getSharedToolUseSection()` - правила использования инструментов
   - `getToolUseGuidelinesSection()` - детальное руководство
   - `addCustomInstructions()` - пользовательские правила

2. **Tool Descriptions** - для каждого доступного инструмента
   - `getReadFileDescription()`
   - `getWriteToFileDescription()`
   - `getEditFileDescription()` (если FastApply включен)
   - `getSearchFilesDescription()`
   - `getCodebaseSearchDescription()` (если индекс доступен)
   - `getExecuteCommandDescription()`
   - `getListFilesDescription()`
   - `getAttemptCompletionDescription()`
   - И т.д.

3. **User Message** + **Environment Details**

4. **AI Response** → Tool Use XML/JSON

5. **Tool Execution** → Result

6. **Repeat** до attempt_completion

---

## 2. Code Search Pipeline (Пайплайн поиска кода)

**Описание:** Многоуровневый поиск кода - от семантического поиска до детального чтения файлов.

### ASCII Schema:

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER TASK                                     │
│           "Find authentication code"                             │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│           STEP 1: CODEBASE_SEARCH (Semantic)                     │
│  Prompt: codebase_search tool description                        │
│  Input: { query: "authentication code", path: "" }               │
│  Output: List of relevant files ranked by relevance              │
│    - src/auth/login.ts (score: 0.95)                             │
│    - src/auth/jwt.ts (score: 0.89)                               │
│    - src/middleware/auth.ts (score: 0.82)                        │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│           STEP 2: LIST_CODE_DEFINITION_NAMES                     │
│  Prompt: list_code_definition_names tool description             │
│  Input: { path: "src/auth/" }                                    │
│  Output: Class/function names overview                           │
│    - class AuthService                                           │
│    - function validateCredentials()                              │
│    - function generateToken()                                    │
│    - class JWTManager                                            │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│           STEP 3: SEARCH_FILES (Regex refinement)                │
│  Prompt: search_files tool description                           │
│  Input: { path: "src/auth", regex: "password.*hash",             │
│          file_pattern: "*.ts" }                                  │
│  Output: Specific matches with context                           │
│    - src/auth/login.ts:45: const hashedPassword = ...            │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│           STEP 4: READ_FILE (Detailed examination)               │
│  Prompt: read_file tool description                              │
│  Input: {                                                        │
│    files: [                                                      │
│      { path: "src/auth/login.ts", line_range: "1-100" },        │
│      { path: "src/auth/jwt.ts", line_range: "1-80" }            │
│    ]                                                             │
│  }                                                               │
│  Output: Line-numbered file content for analysis                 │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                AI ANALYSIS & DECISION                            │
│  AI now has all necessary context to:                            │
│  - Understand authentication implementation                      │
│  - Plan modifications if needed                                  │
│  - Provide explanation to user                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Критическое правило:

**ВСЕГДА** начинать с `codebase_search` при исследовании нового кода (из Rules Section):

```
**CRITICAL: For ANY exploration of code you haven't examined yet in this
conversation, you MUST use the `codebase_search` tool FIRST before using
search_files or other file exploration tools.**
```

### Данные между промтами:

- **codebase_search** → список релевантных файлов → передается в контекст
- **list_code_definition_names** → структура кода → передается в контекст
- **search_files** → конкретные совпадения с контекстом → передается в контекст
- **read_file** → полное содержимое → используется для редактирования

---

## 3. Code Editing Pipeline (Пайплайн редактирования кода)

**Описание:** Различные стратегии редактирования кода в зависимости от доступных инструментов.

### ASCII Schema (FastApply Mode - Morph/Relace):

```
┌─────────────────────────────────────────────────────────────────┐
│              USER REQUEST: "Add error handling"                  │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│           STEP 1: READ_FILE (Get current code)                   │
│  Input: { path: "src/api/users.ts" }                             │
│  Output: Line-numbered content                                   │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│           STEP 2: EDIT_FILE (FastApply with Morph)               │
│  Prompt: edit_file tool description + FastApply instructions     │
│  Input: {                                                        │
│    target_file: "src/api/users.ts",                              │
│    instructions: "Adding try-catch error handling to async       │
│                   function",                                     │
│    code_edit: "                                                  │
│      async function getUser(id: string) {                        │
│        // ... existing code ...                                  │
│        try {                                                     │
│          const user = await db.users.findById(id);               │
│          return user;                                            │
│        } catch (error) {                                         │
│          logger.error('Failed to fetch user', error);            │
│          throw new AppError('User not found', 404);              │
│        }                                                         │
│        // ... existing code ...                                  │
│      }                                                           │
│    "                                                             │
│  }                                                               │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         MORPH MODEL PROCESSING (Apply Model)                     │
│  - Парсит code_edit                                              │
│  - Находит секции "// ... existing code ..."                     │
│  - Применяет изменения к оригинальному файлу                     │
│  - Сохраняет отступы и стиль                                     │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│              RESULT: File updated                                │
│  Diff preview shown to user                                      │
└─────────────────────────────────────────────────────────────────┘
```

### Промты в FastApply режиме:

1. **System Prompt** включает:
   ```
   **Morph FastApply is enabled.** You have access to the `edit_file` tool
   which uses a specialized model optimized for intelligent code
   understanding and modification.

   **ONLY use the edit_file tool for file modifications.** Traditional
   editing tools (apply_diff, write_to_file, insert_content,
   search_and_replace) are disabled in Morph mode.
   ```

2. **edit_file tool description** с инструкциями по формату:
   ```
   // ... existing code ...
   FIRST_EDIT
   // ... existing code ...
   SECOND_EDIT
   // ... existing code ...
   ```

### ASCII Schema (Traditional Mode - apply_diff/write_to_file):

```
┌─────────────────────────────────────────────────────────────────┐
│              USER REQUEST: "Add error handling"                  │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│           STEP 1: READ_FILE                                      │
│  Input: { path: "src/api/users.ts" }                             │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
         ┌─────────────┴──────────────┐
         │                            │
         ▼                            ▼
┌──────────────────┐        ┌──────────────────┐
│  STEP 2A:        │        │  STEP 2B:        │
│  APPLY_DIFF      │   OR   │  WRITE_TO_FILE   │
│  (surgical edit) │        │  (full rewrite)  │
└────────┬─────────┘        └────────┬─────────┘
         │                           │
         └─────────────┬─────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│              RESULT: File updated                                │
└─────────────────────────────────────────────────────────────────┘
```

### Выбор стратегии редактирования:

Из Rules Section:
```
- For editing files, you have access to these tools: apply_diff (for
  surgical edits - targeted changes to specific lines or functions),
  write_to_file (for creating new files or complete file rewrites).

- You should always prefer using other editing tools over write_to_file
  when making changes to existing files since write_to_file is much slower
  and cannot handle large files.
```

---
