# Using Claude Code to Create TRDs

This guide documents how to use Claude Code to create a Technical Requirements
Document (TRD) using the `trd-template.md` in this directory.

## Overview

Claude Code can help you create comprehensive TRDs through an interactive
back-and-forth conversation. Instead of filling out the template manually, you
can describe your feature and Claude will ask clarifying questions to help you
think through all aspects of the design.

## How to Use

### 1. Start with a Clear Request

Begin by telling Claude what feature you want to document and ask it to help you
fill out the TRD:

```txt
I'm creating a TRD for a feature called [Feature Name].
[Brief description of the feature and context about your product].
Go through and ask me questions to fill out this TRD.
If something is missing or needs more details, ask me about it.
```

### 2. Answer Questions Iteratively

Claude will ask targeted questions about different sections of the TRD:

- **Problem & Context**: What pain points exist? What's the scale?
- **Goal**: What's the intended outcome?
- **Approach**: How will it work? What are the constraints?
- **Implementation**: Data models, APIs, UI flows
- **Rollout**: Feature flags, design partners, GA criteria
- **Tech Ladder**: Incremental deliverables and milestones

After each set of answers, Claude will update the TRD and continue asking questions.

### 3. Iterate on Details

As the conversation progresses:

- Claude will ask for clarification when needed
- You can request changes to the TRD structure or content
- Claude can add diagrams (Mermaid.js) to visualize architecture
- You can ask Claude to document queries, research, or other context

### 4. Review and Refine

Throughout the process:

- Ask Claude to show you specific sections for review
- Request additions like risk analysis, metrics, or scope clarifications
- Refine the sequencing of deliverables based on your priorities

## Example Workflow

Here's a real example from creating a Test Collections TRD:

1. **Initial request**: Described the feature and asked Claude to fill out the TRD
2. **Problem exploration**: Claude asked about pain points, scale, and existing
   functionality
3. **Approach discussion**: Discussed how collections would be defined and managed
4. **Technical details**: Covered data models, storage, and performance constraints
5. **Delivery planning**: Broke down the work into incremental checkpoints
6. **Architecture diagram**: Created a Mermaid diagram showing data flows
7. **Final refinements**: Added risks, rollout criteria, and scope boundaries

## Tips for Best Results

### Be Specific About Context

- Mention your product's functionality
- Describe existing systems that relate to the feature
- Provide scale information (number of users, data volume, etc.)

### Think Incrementally

- Focus on MVP first, then iterate
- Claude will help you sequence work into small deliverables
- Don't over-engineer the initial version

### Document Research

- If you run queries or research to answer Claude's questions, share them
- Claude can document these in the TRD for future reference
- This helps future readers understand the decisions

### Use Diagrams

- Ask Claude to create Mermaid diagrams for architecture
- Visual representations help communicate complex flows
- Claude can iterate on diagrams based on your feedback

### Iterate on Sequencing

- Your initial plan may change as you discuss details
- Don't hesitate to reorder or restructure the tech ladder
- Claude will update the TRD to reflect your revised thinking

## What Claude Will Help You Create

A complete TRD includes:

- **Problem statement** with context and scale
- **Clear goal** and scope boundaries
- **Approach** with constraints and trade-offs
- **Data models** and storage decisions
- **Implementation description** with technical details
- **Metrics** to track success
- **Rollout plan** with feature flags and GA criteria
- **Tech ladder** with incremental deliverables
- **Architecture diagrams** showing data flows
- **Risks and mitigations**
- **Documentation plan** for internal and external users

## Benefits of This Approach

- **Thorough**: Claude asks questions you might not think of
- **Fast**: Interactive conversation is faster than manual writing
- **Iterative**: Easy to revise as you clarify your thinking
- **Documented**: Decisions and research are captured in the TRD
- **Consistent**: Follows the template structure
- **Visual**: Diagrams help communicate complex ideas

## Getting Started

1. Copy or create a new file from `trd-template.md`
2. Open Claude Code in your terminal
3. Start the conversation with your feature description
4. Answer Claude's questions and iterate on the content
5. Review the final TRD and make any manual adjustments needed
