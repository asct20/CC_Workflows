# Command: Analyze Software Requirements

## Purpose

Systematically analyze software requirements from an input file using a Software Analyst tool, generating a comprehensive report and updating the source document.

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

- Run Software Analyst tool with the following guidelines:
  - Input: Full path to requirements document
  - Generate structured analysis report

### 3. Report Generation and Documentation

Output Format:

```md
## SOFTWARE ANALYST REPORT

### 1. Requirements Overview

- Total Requirements Identified: [count]
- Completeness Score: [percentage]
- Complexity Level: [Low/Medium/High]

### 2. User Stories

#### Confirmed user stories

- [List of clear, BDD style user stories for unambiguous requirements]
- **Each user story should be numbered as `S001`, `S002`, etc..**

#### Ambiguous user stories

- [List of user stories for requirements that are ambiguous]

#### Improvement Recommendations

- [Potential suggestions for requirements not included in the initial prompt, in user story format]

### 3. File References

- Any file reference should include a clickable link with absolute path and line number, i.e. `[filename.ts](file:///absolute/path/to/file.ts#L20)` and a code snippet.

### 4. Metadata

- Analysis Timestamp: [current datetime]
- Analysis Tool Name: [tool name]

## INITIAL REQUIREMENTS

[Original file contents verbatim]
```

### 4. File Updates

- Append Software Analyst report to the original file
- Preserve original content
- Use clear section delineation
- Add timestamp and analysis metadata

### 5. Post-Analysis Recommendations

- Review generated report manually
- Seek clarifications for ambiguous requirements
- Iteratively refine requirements document

## Output Expectations

- Comprehensive, structured analysis
- Preservation of original document
- **Each user story should be numbered as `S001`, `S002`, etc..**
