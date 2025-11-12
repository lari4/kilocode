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

## 4. Autocomplete Pipeline (FIM - Fill-in-the-Middle)

**Описание:** Автодополнение кода в реальном времени на основе контекста до и после курсора.

### ASCII Schema:

```
┌─────────────────────────────────────────────────────────────────┐
│          USER TYPING IN EDITOR                                   │
│  const user = {                                                  │
│    name: "John",                                                 │
│    █ <-- cursor position                                         │
│  }                                                               │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│           CONTEXT EXTRACTION                                     │
│  Prefix: "const user = {\n  name: \"John\",\n  "                 │
│  Suffix: "\n}"                                                   │
│  Recent edits, viewed files, cursor position                     │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         FIM PROMPT CONSTRUCTION (model-specific)                 │
│                                                                  │
│  Example for CodeLlama:                                          │
│  <PRE> const user = {\n  name: "John",\n   <SUF> \n} <MID>       │
│                                                                  │
│  Example for DeepSeek:                                           │
│  <｜fim▁begin｜>const user = {...}<｜fim▁hole｜>\n}<｜fim▁end｜>  │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         AUTOCOMPLETE MODEL INFERENCE                             │
│  (Fast small model: CodeLlama, DeepSeek, Qwen, etc.)             │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│           COMPLETION GENERATED                                   │
│  age: 25,                                                        │
│  email: "john@example.com"                                       │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         GHOST TEXT DISPLAYED                                     │
│  const user = {                                                  │
│    name: "John",                                                 │
│    age: 25,          <-- gray ghost text                         │
│    email: "john@example.com"                                     │
│  }                                                               │
└─────────────────────────────────────────────────────────────────┘
```

### Промты по моделям:

1. **Stable Code FIM**:
   ```
   <fim_prefix>{prefix}<fim_suffix>{suffix}<fim_middle>
   ```

2. **Code Llama FIM**:
   ```
   <PRE> {prefix} <SUF>{suffix} <MID>
   ```

3. **DeepSeek FIM**:
   ```
   <｜fim▁begin｜>{prefix}<｜fim▁hole｜>{suffix}<｜fim▁end｜>
   ```

4. **Qwen Coder FIM**:
   ```
   <|fim_prefix|>{prefix}<|fim_suffix|>{suffix}<|fim_middle|>
   ```

### Данные в промт:

- **prefix**: код до курсора (ограниченный размер окна)
- **suffix**: код после курсора (ограниченный размер окна)
- **recent snippets**: недавно просмотренные фрагменты кода
- **file context**: контекст текущего файла

---

## 5. Next Edit Pipeline (Предсказание следующего редактирования)

**Описание:** Интеллектуальное предсказание следующих изменений на основе истории редактирования и контекста.

### ASCII Schema (Instinct Model):

```
┌─────────────────────────────────────────────────────────────────┐
│         USER MAKING CHANGES IN EDITOR                            │
│  Recently: Added function signature, started implementation       │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         CONTEXT GATHERING                                        │
│  1. Recently viewed snippets (tagged with <|snippet|>)           │
│  2. Edit diff history (most recent → least recent)               │
│  3. Current file excerpt with editable region:                   │
│     <|editable_region_start|>                                    │
│       function calculateTotal() {                                │
│         <|user_cursor_is_here|>                                  │
│       }                                                          │
│     <|editable_region_end|>                                      │
│  4. Related context files (tagged with <|context_file|>)         │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         INSTINCT SYSTEM PROMPT                                   │
│  "You are Instinct, an intelligent next-edit predictor..."       │
│                                                                  │
│  Your task: Predict and complete the changes the developer       │
│  would have made next in the editable region.                    │
│                                                                  │
│  # Steps                                                         │
│  1. Review Context                                               │
│  2. Evaluate Current Code                                        │
│  3. Suggest Edits                                                │
│  4. Maintain Consistency                                         │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         USER PROMPT                                              │
│  "### Context                                                    │
│   <|context_file|> src/utils/math.ts                             │
│   <|snippet|> function add(a, b) { return a + b; }               │
│                                                                  │
│   ### User Edits:                                                │
│   + function calculateTotal() {                                  │
│   +   // TODO                                                    │
│                                                                  │
│   ### User Excerpt:                                              │
│   <|editable_region_start|>                                      │
│   function calculateTotal() {                                    │
│     <|user_cursor_is_here|>                                      │
│   }                                                              │
│   <|editable_region_end|>"                                       │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         INSTINCT MODEL INFERENCE                                 │
│  Analyzes patterns, context, recent edits                        │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         PREDICTED NEXT EDIT                                      │
│  function calculateTotal() {                                     │
│    const items = cart.getItems();                                │
│    return items.reduce((sum, item) => sum + item.price, 0);      │
│  }                                                               │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         SUGGESTION DISPLAYED TO USER                             │
│  (User can accept, reject, or modify)                            │
└─────────────────────────────────────────────────────────────────┘
```

### Промты:

1. **INSTINCT_SYSTEM_PROMPT** - системный промт с описанием роли
2. **INSTINCT_USER_PROMPT_PREFIX** - префикс для пользовательского запроса
3. **Context markers**:
   - `<|editable_region_start|>` / `<|editable_region_end|>`
   - `<|user_cursor_is_here|>`
   - `<|context_file|>` / `<|snippet|>`

### Данные между шагами:

- **Context gathering** → tagged snippets + edit history + cursor position
- **System + User prompts** → Instinct model
- **Model output** → только измененная editable region (без тегов)

---

## 6. Support Prompt Pipeline (Быстрые действия)

**Описание:** Одношаговые операции для улучшения кода, объяснений, исправлений и т.д.

### ASCII Schema (EXPLAIN):

```
┌─────────────────────────────────────────────────────────────────┐
│         USER SELECTS CODE & CLICKS "EXPLAIN"                     │
│  Selected: lines 45-60 in src/auth/jwt.ts                        │
│  function verifyToken(token: string) { ... }                     │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         SUPPORT PROMPT: EXPLAIN                                  │
│  Template:                                                       │
│  "Explain the following code from file path                      │
│   ${filePath}:${startLine}-${endLine}                            │
│                                                                  │
│   ```                                                            │
│   ${selectedText}                                                │
│   ```                                                            │
│                                                                  │
│   Please provide a clear and concise explanation including:      │
│   1. The purpose and functionality                               │
│   2. Key components and their interactions                       │
│   3. Important patterns or techniques used"                      │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         FILLED PROMPT                                            │
│  "Explain the following code from file path                      │
│   src/auth/jwt.ts:45-60                                          │
│                                                                  │
│   ```                                                            │
│   function verifyToken(token: string) {                          │
│     const decoded = jwt.verify(token, SECRET_KEY);               │
│     return decoded;                                              │
│   }                                                              │
│   ```                                                            │
│                                                                  │
│   Please provide a clear and concise explanation..."             │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         AI MODEL PROCESSING                                      │
│  (Standard conversation model)                                   │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         EXPLANATION RESPONSE                                     │
│  "This function verifies a JWT token:                            │
│   1. Purpose: Validates authentication tokens                    │
│   2. Components: Uses jsonwebtoken library to verify             │
│   3. Pattern: Standard JWT verification with secret key"         │
└─────────────────────────────────────────────────────────────────┘
```

### Все Support Prompts:

1. **ENHANCE** - улучшает пользовательский промт
2. **CONDENSE** - сжимает разговор в резюме
3. **EXPLAIN** - объясняет код
4. **FIX** - исправляет ошибки (с diagnostics)
5. **IMPROVE** - предлагает улучшения
6. **ADD_TO_CONTEXT** - просто добавляет код в контекст
7. **TERMINAL_GENERATE** - генерирует команду
8. **TERMINAL_EXPLAIN** - объясняет команду
9. **TERMINAL_FIX** - исправляет команду
10. **COMMIT_MESSAGE** - генерирует conventional commit

### Данные в промты:

Параметры для подстановки:
- `${filePath}` - путь к файлу
- `${startLine}`, `${endLine}` - диапазон строк
- `${selectedText}` - выбранный код
- `${diagnosticText}` - ошибки (для FIX)
- `${userInput}` - дополнительный ввод пользователя
- `${terminalContent}` - содержимое терминала
- `${operatingSystem}`, `${shell}`, `${currentDirectory}` - системный контекст

---

## 7. Task Creation Pipeline (Создание подзадач)

**Описание:** Делегирование сложных задач в отдельные контексты с передачей необходимой информации.

### ASCII Schema:

```
┌─────────────────────────────────────────────────────────────────┐
│         USER REQUEST: Complex multi-step task                    │
│  "Refactor authentication system and update all dependencies"    │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         AI DECIDES TO SPLIT INTO SUBTASKS                        │
│  Analysis: This requires multiple independent operations          │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         TOOL: NEW_TASK                                           │
│  Input: {                                                        │
│    description: "Refactor authentication to use JWT tokens"      │
│    context: "Current auth uses sessions. Files: src/auth/*"      │
│  }                                                               │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         NEW TASK CONTEXT CREATED                                 │
│  - Fresh conversation context                                    │
│  - Provided context injected as initial message                  │
│  - Independent tool execution                                    │
│  - Can use all available tools                                   │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         SUBTASK EXECUTION                                        │
│  Follows standard Main Conversation Pipeline:                    │
│  1. System prompt assembly                                       │
│  2. Context analysis                                             │
│  3. Tool execution (read, write, search, etc.)                   │
│  4. Attempt completion                                           │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         SUBTASK RESULT RETURNED                                  │
│  Summary of changes made, files modified, etc.                   │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         MAIN TASK CONTINUES                                      │
│  Can create more subtasks or proceed with next steps             │
└─────────────────────────────────────────────────────────────────┘
```

### Промты:

1. **new_task tool description** - описание инструмента создания подзадачи
2. **newTaskToolResponse** - специальный промт для передачи контекста в новую задачу
3. **Support Prompt: NEW_TASK** - шаблон для форматирования задачи

### Context handoff (передача контекста):

Из `commands.ts`:
```typescript
newTaskToolResponse: (contextDetails: ContextDetailsSection[]) => ({
  response: `Creating new task with provided context...`,
  contextDetails: contextDetails  // Передается в новый контекст
})
```

---

## 8. Mode Switching Pipeline (Переключение режимов)

**Описание:** Смена режима работы агента (code → architect → ask и т.д.) с изменением доступных инструментов и правил.

### ASCII Schema:

```
┌─────────────────────────────────────────────────────────────────┐
│         CURRENT MODE: CODE                                       │
│  Available tools: all file operations, command execution, etc.   │
│  File restrictions: none                                         │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         USER/AI REQUESTS MODE SWITCH                             │
│  Tool: SWITCH_MODE                                               │
│  Input: { mode: "architect" }                                    │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         MODE CONFIGURATION LOADED                                │
│  From: .kilocode/modes/architect.yaml                            │
│                                                                  │
│  name: Architect                                                 │
│  slug: architect                                                 │
│  roleDefinition: "Expert software architect..."                  │
│  fileRestriction: "\\.md$"  (only markdown files!)               │
│  toolGroups: ["read", "write_markdown"]                          │
│  customInstructions: "Focus on design, not implementation"       │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         SYSTEM PROMPT REBUILT                                    │
│  1. Capabilities - restricted by toolGroups                      │
│  2. Rules - includes file restriction warnings:                  │
│     "Some modes have restrictions on which files they can edit.  │
│      If you attempt to edit a restricted file, the operation     │
│      will be rejected with a FileRestrictionError"               │
│  3. Modes - shows current mode: "architect"                      │
│  4. Custom Instructions - mode-specific rules from:              │
│     - .kilocode/rules-architect/                                 │
│     - mode's customInstructions field                            │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         NEW MODE: ARCHITECT                                      │
│  Available tools: read_file, write_to_file (MD only),            │
│                   list_files, ask_followup_question              │
│  File restrictions: Can only edit *.md files                     │
│  Focus: Architecture design, documentation                       │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         EXAMPLE: Trying to edit code.ts                          │
│  AI attempts: edit_file(target_file="src/app.ts", ...)           │
│  Result: ❌ FileRestrictionError                                 │
│          "architect mode can only edit files matching \\.md$"    │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         AI FOLLOWS RESTRICTION                                   │
│  Creates ARCHITECTURE.md instead with design decisions           │
└─────────────────────────────────────────────────────────────────┘
```

### Промты при переключении режима:

1. **Modes Section** обновляется:
   ```
   These are the currently available modes:
   * "Code" mode (code) - General coding assistant
   * "Architect" mode (architect) - Software architecture and design  ⭐ CURRENT
   * "Ask" mode (ask) - Answer questions without making changes
   ```

2. **Mode-specific custom instructions** загружаются из:
   - `.kilocode/rules-{mode}/` директории
   - Mode YAML config `customInstructions` field

3. **Tool descriptions** фильтруются по `toolGroups`:
   - Только инструменты из разрешенных групп включаются в промт

4. **File restriction rules** добавляются в Rules Section

### Данные между состояниями:

- **Current mode config** → определяет доступные tools
- **File restrictions** → валидируются при каждом tool use
- **Mode-specific rules** → добавляются в Custom Instructions
- **Tool groups** → фильтруют tool descriptions в system prompt

---

## 9. Command Execution Pipeline (Выполнение команд)

**Описание:** Запуск терминальных команд с мониторингом выполнения и обработкой результатов.

### ASCII Schema:

```
┌─────────────────────────────────────────────────────────────────┐
│         AI DECIDES TO RUN COMMAND                                │
│  Tool: execute_command                                           │
│  Input: { command: "npm install", cwd: "/project/frontend" }     │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         USER APPROVAL REQUIRED                                   │
│  User sees: "Run command: npm install"                           │
│  User action: Approve / Reject                                   │
└──────────────────────┬──────────────────────────────────────────┘
                       │ Approved
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         COMMAND EXECUTION IN TERMINAL                            │
│  - Creates new terminal instance                                 │
│  - Sets working directory (cwd)                                  │
│  - Executes command                                              │
│  - Streams output in real-time                                   │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
         ┌─────────────┴──────────────┐
         │                            │
         ▼                            ▼
┌──────────────────┐        ┌──────────────────┐
│  LONG-RUNNING    │        │  QUICK COMMAND   │
│  (npm run dev)   │        │  (ls -la)        │
│  Keeps running   │        │  Completes       │
└────────┬─────────┘        └────────┬─────────┘
         │                           │
         │                           ▼
         │                  ┌──────────────────┐
         │                  │  OUTPUT CAPTURED │
         │                  │  Exit code: 0    │
         │                  └────────┬─────────┘
         │                           │
         └─────────────┬─────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         RESULT RETURNED TO AI                                    │
│  Success: true/false                                             │
│  Output: stdout + stderr                                         │
│  Exit code: 0 (or error code)                                    │
│  Active: true/false (still running)                              │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│         AI PROCESSES RESULT                                      │
│  - Checks for errors in output                                   │
│  - May need to run additional commands                           │
│  - May need to fix issues                                        │
│  - Proceeds to next step or attempt_completion                   │
└─────────────────────────────────────────────────────────────────┘
```

### Промты и правила:

From Rules Section:
```
- You can use the execute_command tool to run commands on the user's
  computer whenever you feel it can help accomplish the user's task.
  When you need to execute a CLI command, you must provide a clear
  explanation of what the command does.

- Before executing commands, check the "Actively Running Terminals"
  section in environment_details. If present, consider how these active
  processes might impact your task.

- When executing commands, if you don't see the expected output, assume
  the terminal executed the command successfully and proceed with the task.
```

### Environment Details включают:

```
Actively Running Terminals:
- Terminal 1: npm run dev (running for 5 minutes)
- Terminal 2: tail -f logs/app.log (running for 2 minutes)
```

### Данные в цикле:

1. **Command string + cwd** → Terminal execution
2. **Streaming output** → показывается пользователю
3. **Exit code + final output** → возвращается AI
4. **AI analysis** → следующий шаг или completion

---

## 10. Complete Task Flow Example (Полный пример)

**Описание:** Реальный сценарий от начала до конца, показывающий комбинацию всех пайплайнов.

### Задача: "Add email validation to user registration"

```
┌─────────────────────────────────────────────────────────────────┐
│ STEP 1: USER MESSAGE                                             │
│ "Add email validation to user registration"                      │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 2: SYSTEM PROMPT ASSEMBLY                                   │
│ - All sections loaded (Capabilities, Rules, Modes, etc.)         │
│ - Tool descriptions for all available tools                      │
│ - Custom instructions from .kilocode/rules/                      │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 3: AI ANALYSIS & PLANNING                                   │
│ AI thinks: Need to find registration code first                  │
│ Decision: Use codebase_search (required by rules!)               │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 4: CODEBASE_SEARCH                                          │
│ Tool: codebase_search                                            │
│ Input: { query: "user registration email", path: "" }            │
│ Output: [                                                        │
│   "src/auth/register.ts" (score: 0.93),                          │
│   "src/validators/user.ts" (score: 0.87),                        │
│   "src/models/User.ts" (score: 0.81)                             │
│ ]                                                                │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 5: READ_FILE (multiple files)                               │
│ Tool: read_file                                                  │
│ Input: {                                                         │
│   files: [                                                       │
│     { path: "src/auth/register.ts" },                            │
│     { path: "src/validators/user.ts" }                           │
│   ]                                                              │
│ }                                                                │
│ Output: Line-numbered content of both files                      │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 6: AI ANALYZES CODE                                         │
│ Found:                                                           │
│ - register.ts has registration logic                             │
│ - validators/user.ts exists but no email validation              │
│ - Need to add email validation function                          │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 7: EDIT_FILE (add email validator)                          │
│ Tool: edit_file (FastApply mode)                                 │
│ Input: {                                                         │
│   target_file: "src/validators/user.ts",                         │
│   instructions: "Adding email validation function with regex",   │
│   code_edit: "                                                   │
│     // ... existing code ...                                     │
│     export function validateEmail(email: string): boolean {      │
│       const emailRegex = /^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$/;       │
│       return emailRegex.test(email);                             │
│     }                                                            │
│     // ... existing code ...                                     │
│   "                                                              │
│ }                                                                │
│ Result: ✅ File updated                                          │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 8: EDIT_FILE (use validator in registration)                │
│ Tool: edit_file                                                  │
│ Input: {                                                         │
│   target_file: "src/auth/register.ts",                           │
│   instructions: "Import and use email validation",               │
│   code_edit: "                                                   │
│     import { validateEmail } from '../validators/user';          │
│     // ... existing code ...                                     │
│     export async function register(email: string, password) {    │
│       if (!validateEmail(email)) {                               │
│         throw new Error('Invalid email format');                 │
│       }                                                          │
│       // ... existing code ...                                   │
│     }                                                            │
│   "                                                              │
│ }                                                                │
│ Result: ✅ File updated                                          │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 9: EXECUTE_COMMAND (run tests)                              │
│ Tool: execute_command                                            │
│ Input: { command: "npm test -- register" }                       │
│ Output: ✅ All tests passed                                      │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 10: ATTEMPT_COMPLETION                                      │
│ Tool: attempt_completion                                         │
│ Input: {                                                         │
│   result: "Added email validation to user registration:          │
│            - Created validateEmail() function in                 │
│              src/validators/user.ts                              │
│            - Updated register() in src/auth/register.ts to use   │
│              email validation                                    │
│            - All tests passing"                                  │
│ }                                                                │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ TASK COMPLETED ✅                                                │
└─────────────────────────────────────────────────────────────────┘
```

### Промты использованные:

1. System Prompt (все секции)
2. codebase_search description
3. read_file description
4. edit_file description (FastApply mode)
5. execute_command description
6. attempt_completion description

### Данные переданные между шагами:

- **User message** → AI context
- **codebase_search results** → файлы для чтения
- **read_file content** → анализ и планирование
- **Code analysis** → план редактирования
- **Edit results** → подтверждение изменений
- **Test results** → финальное подтверждение

---

## Summary (Итоговая сводка)

### Все пайплайны в приложении:

1. ✅ **Main Conversation Pipeline** - основной цикл общения
2. ✅ **Code Search Pipeline** - многоуровневый поиск кода
3. ✅ **Code Editing Pipeline** - редактирование (FastApply/Traditional)
4. ✅ **Autocomplete Pipeline** - FIM автодополнение
5. ✅ **Next Edit Pipeline** - предсказание следующего редактирования
6. ✅ **Support Prompt Pipeline** - быстрые действия
7. ✅ **Task Creation Pipeline** - создание подзадач
8. ✅ **Mode Switching Pipeline** - переключение режимов
9. ✅ **Command Execution Pipeline** - выполнение команд
10. ✅ **Complete Task Flow** - комбинированный сценарий

### Ключевые принципы взаимодействия:

1. **Итеративность**: Один tool use → результат → следующий tool use
2. **Контекстность**: Каждый шаг информирован предыдущими результатами
3. **Безопасность**: User approval для critical operations
4. **Модульность**: Промты собираются из независимых секций
5. **Адаптивность**: Разные стратегии для разных моделей

---
