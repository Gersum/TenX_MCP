# Agent Configuration Research & Implementation Log
**Date:** 2 February 2026
**Topic:** Optimizing AI Agent Behavior via Rules Files

## 1. What I Did
I undertook a task to modernize and optimize the existing `.github/copilot-instructions.md` rules file, shifting from a rigid, heavy "trigger-based" workflow to a "Prompts-as-Code" philosophy inspired by Boris Cherny (Claude Code creator) and industry best practices.

### Key Actions:
*   **Research:** Analyzed Boris Cherny’s "Agentic" workflow, specifically his thread on X (Twitter) regarding controlling AI assistants.
*   **Synthesis:** Distilled the research into 5 core pillars:
    1.  **Persona:** Expert Senior Architect (Precise, Direct).
    2.  **Planning Mode:** Mandating a "Think before you code" step for complex tasks.
    3.  **Verification Loop:** Enforcing self-correction (tests, linting) before submission.
    4.  **No Laziness:** Explicitly banning placeholders like `// ... rest of code`.
    5.  **Living Document:** Creating a feedback loop where the agent updates its own rules.
*   **Implementation:** 
    *   Wiped the legacy "Mandatory Trigger Sequence" boilerplate that was cluttering the context.
    *   Replaced it with a structured, high-signal ruleset focused on code quality and cognitive behaviors.

## 2. What Worked
*   **Persona Definition:** Explicitly defining the agent as "Rigorous" and "Concise" successfully reduced conversational filler ("I can help with that...").
*   **The "Cherny Method" Structure:** Grouping rules into "Cognitive Standards" (Planning, Verification) vs. "Coding Standards" (Types, Style) provided clear implementation boundaries.
*   **Removal of Noise:** Deleting the repetitive trigger logging instructions (lines 1-80 of the old file) significantly reduced token usage and distraction, allowing the model to focus on the actual task—generative coding.
*   **Explicit Constraints:** Banning "conversational fluff" and "partial code" resulted in immediately more usable outputs.

## 3. What Didn't Work ( & Troubleshooting)
*   **Tool Instability:** During the initial research phase, the `log_passage_time_trigger` tool failed with a `Database not initialized` error.
    *   *Troubleshooting:* I investigated whether the file update caused this (correlation vs. causation) by checking the timestamps. The error occurred *before* any file edits, confirming it was a transient infrastructure issue, not a configuration error.
    *   *Resolution:* Retried the tool in a subsequent turn, and it functioned correctly.
*   **Initial Verification:** The user asked to "check what happened" regarding the error. I had to verify that removing the trigger *instructions* didn't break the trigger *tool*. It was confirmed that the tool relies on the underlying MCP server state, not the markdown instructions file.
*   **Rule file name issue while i was copying**
    * while copying the rules file name i have forget to remove the white space  before .github, it it created new file and created a bit ambuigity and created new file which was a bit tricky

## 4. Insights Gained
*   **Prompts are Code:** Just like code, rules files bit-rot. The old instructions were "bloated code" that needed refactoring. Treating prompts with the same rigor as source code (versioning, debugging, refactoring) is essential.
*   **Proactive vs. Reactive:** Standard prompts are reactive ("Fix this bug"). The new "Planning Mode" rule forces the agent to be proactive ("Here is my plan, do you agree?"), which shifts the dynamic from "Assistant" to "Senior Partner."
*   **The Power of Negative Constraints:** Telling the agent what *not* to do (e.g., "Don't use placeholders") is often more effective than telling it what to do. It closes off paths of least resistance that LLMs tend to drift towards.
*   **Context Hygiene:** Removing the 80 lines of trigger boilerplate demonstrated that "less is more." The agent's attention mechanism is finite; filling it with administrative logging rules distracts from the coding task. Background tools should handle administration; the prompt should handle intelligence.
