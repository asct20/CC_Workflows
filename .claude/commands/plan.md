# Command: Plan Software Implementation

## Purpose

Systematically plan software implementation from an input file using a Software Planner tool, generating a comprehensive report and updating the source document.

## Workflow Steps

### 1. Input File Validation

- [ ] Verify an input file is provided
- If no input file is specified:
  - **DO NOT TRY TO FIND A FILE, ASK THE USER**
  - Prompt the user to provide a requirements document
  - STOP execution if no file is provided
- Validate input file:
  - Confirm file exists

### 2. Software Analyst Tool Execution

- Run Software Planner tool with the following guidelines:
  - Input: Full path to requirements document
  - Generate structured analysis report

### 3. Report Generation and Documentation

Output Format:

```md
## SOFTWARE PLANNER REPORT

### 1. Implementation Plan Overview

- Total Implementation Steps Identified: [count]
- Completeness Score: [percentage]
- Complexity Level: [Low/Medium/High]

### 2. Implementation Steps

- [List of detailed implementation steps]
- **Each implementation step should be numbered as `I001`, `I002`, etc..**
- Reference user stories from the input file when needed (`S001`, `S002`, etc..)

### 3. Refactoring Recommendations

- [Potential suggestions for refactoring, if current code is not conductive to implementing the requirements]
- **Each refactoring recommendation should be numbered as `R001`, `R002`, etc..**

### 4. File References

- Any file reference should include a clickable link with absolute path and line number, i.e. `[filename.ts](file:///absolute/path/to/file.ts#L20)` and a code snippet.

### 5. Metadata

- Analysis Timestamp: [current datetime]
- Analysis Tool Name: [tool name]

[Original file contents verbatim]
```

### 4. File Updates

- Append Software Planner report to the original file
- Preserve original content
- Use clear section delineation
- Add timestamp and analysis metadata

### 5. Post-Analysis Recommendations

- Review generated report manually
- Seek clarifications for ambiguous requirements
- Iteratively refine requirements document

## Output Expectations

- Comprehensive, structured implementation plan
- Preservation of original document
- **Each implementation step should be numbered as `I001`, `I002`, etc..**
