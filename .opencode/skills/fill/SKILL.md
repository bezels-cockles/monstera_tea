---
name: fill
description: >
  Reads a Python file and implements code for every TODO marker block (comment
  blocks and inline TODO blocks). After implementing each TODO, replaces the
  "## TODO" markers with "## **DONE**" and git commits the result. Use this skill
  whenever the user wants to auto-fill TODO placeholders in a Python file, asks
  to complete stubbed-out code, mentions filling in TODOs, or wants to turn ##
  TODO comments into working implementations. Also triggers for "fill the TODOs",
  "implement the TODOs", "complete the stubs", or any request to resolve pending
  TODO markers in Python source files.
---

# Fill

This skill takes a Python file, finds all `## TODO` marker blocks, implements
the described functionality through a structured five-phase workflow, marks each
as done, and commits the changes.

## Workflow

### Phase 0: Read and Interview

**Goal**: Understand the file and clarify ambiguous requirements before any coding.

1. **Get the file path**: If the user hasn't provided a specific Python file path,
   ask for one. Otherwise, use the path they gave you.

2. **Read the entire file**: Read the full file to understand imports, existing
   functions, class structure, coding conventions, and how TODO code should
   integrate with the rest of the module.

3. **Extract all `## TODO` markers**. Two forms exist, each delimited by empty
   lines (an empty line before the first `## TODO` line and an empty line after
   the last line of the block):

   - **Comment block**: A group of consecutive lines, each starting with `## TODO`,
     bounded by empty lines before and after. For example:
     ```python

     ## TODO: sort the list in ascending order
     ## TODO: use the items parameter
     ## TODO: return the result

     ```
     Each line contributes a requirement or detail. Treat the entire consecutive
     group as one unit.

   - **Inline TODO block**: A block bounded by empty lines that contains `## TODO`
      comment lines mixed with code lines ending with `## TODO`. For example:
      ```python

      ## TODO: compute result from input
      result = placeholder_value  ## TODO: replace with actual computation
      result2 = foo(result)  ## TODO: apply transformation
      ## TODO: return the final result

      ```
      The `## TODO` comment lines provide context and requirements. The code lines
      ending with `## TODO` are stub code to be edited.

4. **Scoping rule**: When addressing a TODO, you may only:
   - **Comment block**: Add new code immediately after the block (replacing the
     `## TODO` comment lines). Never edit existing code outside the block.
   - **Inline TODO block**: Comment out existing code lines within the block, then
     add new implementation code after them. Never delete any code or comments.
     Never edit code outside the block.
   - **Exception**: New imports may be added at the top of the file regardless of
     which TODO requires them.

5. **Read all TODOs before planning**: When a file contains multiple TODO markers,
   read and catalog every one first to understand how they relate. A later TODO
   may depend on an earlier one, or two TODOs may need coordinated changes. Only
   after you have the full picture should you move to Phase 1.

6. **Interview the user**: For each TODO that is vague, underspecified, or has
   ambiguous requirements, ask the user clarifying questions. Batch all questions
   into a single round of questioning. If a TODO is clear and actionable on its
   own, no question is needed. Only proceed to Phase 1 once you have sufficient
   clarity for every TODO.

### Phase 1: Parse and Plan

**Goal**: Produce a concrete implementation plan for each TODO block.

For every TODO marker (comment block or inline TODO block), document:
- **Type**: `comment` or `inline`
- **Location**: Line number(s) of the entire block, including empty-line boundaries
- **Description**: What needs to be implemented or changed
- **Surrounding context**: Function signature, class, nearby code that informs
  the implementation
- **Dependencies**: Whether this TODO depends on another TODO being resolved first
- **Required imports**: Any new imports needed (not yet in the file)
- **Implementation sketch**: Brief outline of the code to write

Once the plan is complete, proceed to Phase 2.

### Phase 2: Code All Blocks via Subagent

**Goal**: Generate implementation code for every TODO by delegating to a subagent.

1. **Order the TODOs**: Resolve dependencies so that prerequisite TODOs are
   implemented first. Independent TODOs can be processed in parallel.

2. **Launch a subagent for each TODO** using the `task` tool.

   **What to pass to each subagent** (the prompt should include):
   - **File path**: The absolute path to the Python file.
   - **Full file content**: The complete contents of the file so the subagent has
     full context (imports, class/function structure, coding conventions).
   - **TODO type**: `comment` or `inline`.
   - **TODO block content**: The exact text of the TODO block (all lines from the
     first `## TODO` line to the last), so the subagent knows what to implement.
   - **Block boundaries**: The start and end line numbers of the TODO block,
     including the surrounding empty lines.
   - **Surrounding context**: A few lines of code before and after the block so
     the subagent understands the local scope (e.g., function parameters, class
     methods, variable names).
   - **Clarifications**: Any answers from the Phase 0 interview relevant to this
     TODO.
   - **Implementation sketch**: The plan from Phase 1 for this specific TODO.
   - **Scoping instruction**: For comment blocks -- replace each `## TODO` line
      with a `## **DONE**` line preserving its description, then add new code after.
      For inline TODO blocks -- comment out existing code lines, replace every
      `## TODO` marker with `## **DONE**`, then add new implementation code after.
      Never delete any code or comments. Never touch code outside the block. New
      imports may be added at the top of the file.

   **What each subagent should return**:
   - **Replacement text**: The complete replacement for the TODO block, including
     the `## **DONE**` marker line and all implementation code. This is the exact
     text that will replace the original TODO block lines (without the surrounding
     empty lines).
   - **Start line**: The line number of the first `## TODO` line in the original
     block.
   - **End line**: The line number of the last line of the original TODO block
     (last `## TODO` line or last code line ending with `## TODO`).
   - **New imports** (if any): Any import statements that need to be added at the
     top of the file, as a separate list. If no new imports are needed, return an
     empty list.

3. **Collect all subagent outputs**: Gather the generated code from each subagent.
   If a subagent fails or returns incomplete code, note it for review in Phase 3.

Do NOT apply any code to the file yet. Proceed to Phase 3 with all generated
code blocks collected.

### Phase 3: Review and Apply

**Goal**: The main agent reviews every subagent-generated code block, then applies
the approved code to the file.

1. **Review each code block** against these criteria:
   - **Correctness**: Does the code fulfill the TODO description?
   - **Scoping**: For comment blocks, does the subagent only add code after the
      block? For inline TODO blocks, does the subagent comment out existing code
      and add new code within the block boundaries? No code outside the block
      should be modified (imports at top of file are the only exception).
   - **Style consistency**: Does it match the file's indentation, naming conventions,
     import patterns, and docstring style?
   - **Completeness**: Is the implementation production-quality with no partial
     code or placeholder logic?
   - **No duplication**: Does it avoid duplicating existing functionality in the
     file?
   - **Import hygiene**: Are required imports available (or will they be added)?

2. **Fix issues inline**: If a code block has problems, fix them directly as the
   main agent. Do NOT relaunch the subagent.

3. **Apply all code blocks** to the file:

    - **Comment block**: Replace each `## TODO` line in the block with a corresponding
      `## **DONE**` line, preserving the original description text on each line.
      Then add the implementation code after all `## **DONE**` lines.
      ```python
      ## TODO: sort the list in ascending order
      ## TODO: use the items parameter
      ## TODO: return the result
      ```
      Becomes:
      ```python
      ## **DONE**: sort the list in ascending order
      ## **DONE**: use the items parameter
      ## **DONE**: return the result
      result = sorted(items)
      return result
      ```

    - **Inline TODO block**: Comment out each existing code line within the block
      by prefixing it with `#`. Replace every `## TODO` marker (both standalone
      comment lines and trailing markers on code lines) with `## **DONE**`,
      preserving the original description text. Add new implementation code after
      all `## **DONE**` and commented-out lines. **Never delete any code or comments.
      Never edit code outside the block.**
      ```python
      ## TODO: compute result from input
      result = placeholder_value  ## TODO: replace with actual computation
      result2 = foo(result)  ## TODO: apply transformation
      ## TODO: return the final result
      ```
      Becomes:
      ```python
      ## **DONE**: compute result from input
      # result = placeholder_value  ## **DONE**: replace with actual computation
      # result2 = foo(result)  ## **DONE**: apply transformation
      ## **DONE**: return the final result
      result = compute_from_input(input)
      result2 = transform(result)
      return result2
      ```

4. **Add new imports**: If any implementation requires imports not already in the
   file, add them at the top following the file's import organization.

5. **Write the final file**: Build the complete modified file content in memory
   with all edits applied, then write it out in one operation. This avoids line
   number shifts from incremental edits. Ensure the result is clean -- no duplicate
   code, broken indentation, or leftover TODO fragments.

### Phase 4: Git Commit

**Goal**: Commit the filled TODOs with a descriptive message.

1. Stage the changed file: `git add <file>`
2. Commit with a descriptive message, e.g.:
   - `fill: implement sorting, validation, and export in utils.py`
3. Do NOT push to the remote unless the user explicitly asks

## Edge cases

- **No TODOs found**: If the file contains no `## TODO` markers, tell the user
  and do nothing.
- **Stray inline TODO**: A code line ending with `## TODO` that is not part of a
  properly bounded inline TODO block (no surrounding empty lines, no companion
  `## TODO` comment lines) should be ignored.
- **Vague TODOs**: If a TODO remains unclear after the Phase 0 interview, do your
  best based on surrounding context. If it's truly impossible, leave a brief
  comment explaining what's unclear and skip that TODO (do not mark it DONE).
- **Subagent failure**: If a subagent fails in Phase 2, the main agent should
  implement the TODO directly during Phase 3 review.
- **Already committed code nearby**: Be aware of what's already in the file --
  do not duplicate existing functionality.

