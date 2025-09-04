# Claude Code Workflow

## Goal

- Define a well structured workflow for implementing changes in software:

## Overview

- This workflow is based on Claude Code agents and commands.
- It is based on a single file (report) per prompt, that is updated by each agent/command as they run
- Each item in the report is assigned a unique number so that it is easily referenced throughout the process (either by CC or by you)
- The report file acts as a "memory" for Claude.
  - Always available across Claude sessions
  - Not affected by context compaction
  - Can be committed to source control for record-keeping

### Sub agents

- My own (limited) observation is that sub agents seem to work best to split analyses, planning and implementation, than to work as specialized agents (i.e. UI engineer, tester, etc..). Specialized agents do have their place, but that's out of scope for this project for now.
- Sub agents allows the main agent not to use unnecessary context tokens
  - i.e. analyst could scan the whole code base, but the main context will only keep the relevant information from that

#### Software Anayst

- Reads an initial prompt (that you write)
- Transforms it into user stories
- Analyze existing code for relevant files & code snippets
- Propose potential improvements that are not explicitly part of the input prompt

#### Software Planner

- Reads the analysis from the Software Analyst (mostly the user stories)
- Transforms them into Implementation Steps
- Lists any relevant file & code snipper, with current and recommended implementation
- Recommends refactoring if needed
- Recommends a testing strategy

#### Software Developer

- Reads the Implementation Plan from the Software Planner
- Implements each Implementation Step
- Implements refactoring recommendations if needed
- Writes tests as needed

## Using the workflow

### 1. Write the initial prompt file

- Create a .md file, typically in `<project_root>/.claude/prompts/001_my_prompt.md`
- In that file, describe what you want to implement: new feature, bug fix, improvement, etc..
- It's best to keep this small and focused, and be as descriptive as possible.

### 2. Analyze

- Run `/analyze @<your_prompt_file>`
- This will run the Software Analyst tool, and update the prompt file with the Analyst's report.
- You should manually review the report before continuing, and make any change as needed.

### 3. Plan

- Run `/plan @<your_prompt_file>`
- This will run the Software Planner tool, and update the prompt file with the Planner's report.
- You should manually review the report before continuing, and make any change as needed.

### 4. Implement

- Run `/implement @<your_prompt_file>`
- This will run the Software Developer tool, and update the prompt file with the Developer's report.
