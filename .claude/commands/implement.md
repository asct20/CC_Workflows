# Command: Execute Software Implementation

## Purpose

Implement an Implementation Plan from an input file using a Software Developer tool, generating a comprehensive report and updating the source document.

## Workflow Steps

### 1. Input File Validation

- [ ] Verify an input file is provided
- If no input file is specified:
  - **DO NOT TRY TO FIND A FILE, ASK THE USER**
  - Prompt the user to provide a Implementation Plan document
  - STOP execution if no file is provided
- Validate input file:
  - Confirm file exists

### 2. Software Developer Tool Execution

- Run Software Developer tool with the following guidelines:
  - Input: Full path to Implementation Plan document
  - Generate structured analysis report

### 3. Report Generation and Documentation

Output Format:

```md
## SOFTWARE DEVELOPER REPORT

### 1. Implementation Overview

- Total Implementation Steps Executed: [count]
- Completeness Score: [percentage]

### 2. Changes made

- [List of detailed changes you made]
- **Each change should be numbered as `C001`, `C002`, etc..**
- Reference Implementation Plan steps from the input file when needed (`I001`, `I002`, etc..)

### 3. Refactoring changes made

- [If code was refactored, explain what was done and why]
- **Each refactoring change should be numbered as `RC001`, `RC002`, etc.., and reference the corresponding Refactoring Recommendation number if applicable (`R001`, `R002`, etc..)**

### 4. Tests added

- [List the tests you added, and which change number they relate to (`C001`, `C002`, etc..)]
- **Each test should be numbered as `T001`, `T002`, etc..**

### 5. File References

- Any file reference should include a clickable link with absolute path and line number, i.e. `[filename.ts](file:///absolute/path/to/file.ts#L20)` and a code snippet.

### 6. Metadata

- Analysis Timestamp: [current datetime]
- Analysis Tool Name: [tool name]

[Original file contents verbatim]
```

### 4. File Updates

- Append Software Developer report to the original file
- Preserve original content
- Use clear section delineation
- Add timestamp and analysis metadata

### 5. Post-Analysis Recommendations

- Review generated report manually

## Output Expectations

- Comprehensive, structured implementation report
- Preservation of original document
- **Each change should be numbered as `C001`, `C002`, etc..**
