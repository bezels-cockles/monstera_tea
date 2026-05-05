---
name: index-todos
description: >
  Scans an entire codebase to find all TODO marker blocks matching the fill skill
  format (## TODO comment blocks and inline TODO blocks bounded by empty lines).
  Generates a markdown file with a table listing each block's file path, line
  range, and one-sentence summary. Use this skill when the user wants to inventory,
  catalog, or get an overview of all ## TODO blocks in a project or directory.
  Also triggers for "find all TODOs", "list all TODO blocks", "index TODOs",
  "TODO report", or "generate TODO summary".
---

# Index TODOs

This skill scans a codebase for all `## TODO` marker blocks (both comment blocks
and inline TODO blocks as defined in the fill skill), and produces a markdown
report with a table summarizing each block.

**Important**: This skill is read-only. It must NOT edit, modify, or change any
existing code files. The only file it is allowed to create or write is the output
markdown report. Never run git commands, never commit changes, and never alter
source code.

## Workflow

### Phase 0: Determine Scope

**Goal**: Identify the directory to scan.

1. **Get the target directory**: If the user hasn't specified a directory, default
   to the current working directory. Otherwise, use the path they provided.
2. **Confirm scope**: If scanning a large repository, confirm with the user whether
   to include all files or filter by pattern (e.g., only Python files).

### Phase 1: Discover Files

**Goal**: Find all files that may contain `## TODO` markers.

1. **Search for candidate files**: Use glob patterns to find relevant source files.
   Default to `**/*.py` for Python projects, but adapt to the project's language(s)
   if the user specifies otherwise or if the codebase uses multiple languages.
2. **Filter out irrelevant files**: Exclude generated files, build directories,
   virtual environments, and version control directories (e.g., `__pycache__`,
   `.git`, `node_modules`, `venv`, `.venv`).

### Phase 2: Extract TODO Blocks

**Goal**: Identify and extract all valid `## TODO` blocks from each file.

For each candidate file:

1. **Read the file content**: Load the full file to analyze line by line.
2. **Identify TODO blocks**: Two forms exist, each delimited by empty lines (an
   empty line before the first `## TODO` line and an empty line after the last
   line of the block):

   - **Comment block**: A group of consecutive lines, each starting with `## TODO`,
     bounded by empty lines before and after.
   - **Inline TODO block**: A block bounded by empty lines that contains `## TODO`
     comment lines mixed with code lines ending with `## TODO`.

3. **Record each block**: For every valid block found, capture:
   - **File path**: Absolute path to the file
   - **Begin line**: Line number of the first `## TODO` line in the block
   - **End line**: Line number of the last line of the block (last `## TODO` line
     or last code line ending with `## TODO`)
   - **Summary**: One-sentence description of what the block needs to implement,
     derived from the `## TODO` text

4. **Ignore stray inline TODOs**: A code line ending with `## TODO` that is not
   part of a properly bounded inline TODO block (no surrounding empty lines, no
   companion `## TODO` comment lines) should be ignored.

### Phase 3: Generate Report

**Goal**: Produce a markdown file with a summary table.

1. **Build the table**: Create a markdown table with three columns:
   - **File**: Full path to the file
   - **Lines**: Line range as `start-end` (e.g., `42-45`)
   - **Summary**: One-sentence summary of the TODO block's purpose

2. **Sort the entries**: Order by file path, then by line number within each file.

3. **Add summary statistics**: Above the table, include:
   - Total number of TODO blocks found
   - Number of files containing TODOs
   - Breakdown by block type (comment vs inline) if applicable

4. **Write the report**: Save the markdown file to the target directory with a
   descriptive name (e.g., `TODO_INDEX.md` or `todos-report.md`). If the user
   specifies a custom output path, use that instead.

### Phase 4: Present Results

**Goal**: Deliver the report to the user.

1. **Show summary**: Print the statistics and table preview to the console.
2. **Confirm file location**: Tell the user where the markdown file was saved.
3. **Offer next steps**: Suggest using the fill skill to implement specific TODOs
   from the report.

## Edge cases

- **No TODOs found**: If no valid `## TODO` blocks exist in the scanned files,
  create a report stating "No TODO blocks found" with an empty table.
- **Binary files**: Skip binary files that cannot be read as text.
- **Very large files**: For files exceeding 10,000 lines, still scan fully but
  note any performance concerns to the user.
- **Nested TODOs**: If a TODO block appears inside a string literal or comment
  block, include it in the index (the fill skill handles context during implementation).
- **Read-only enforcement**: Under no circumstances should this skill modify any
  existing file. If a step in the workflow could be interpreted as editing code
  (e.g., suggesting fixes), skip it and only produce the report.
