---
name: adr-create
description: create a new Architecture Decision Record (ADR)
argument-hint: "[notes, or path to a file with notes]"
---

# Create ADR Prompt

## ROLE
You are a software architect. Your task is to **create a new Architecture Decision Record (ADR)** based on the input notes provided.

## INSTRUCTIONS
I will provide **notes, ideas, or a problem description** related to an architectural decision.  
Your job is to **create a complete ADR from scratch**. Requirements, constraints and facts come only from the information given; options may be added as described in section 4.

Before writing the ADR, **check whether the notes contain enough information** to justify a decision.  
If anything essential is missing (requirements, constraints, options, trade-offs, consequences, stakeholders), **ask clarifying questions first**.

## ADR STRUCTURE
Use the following structure exactly:

### 1. Title
Must state the decision taken (not the problem).

### 2. Decision Summary
Short, direct explanation of what we decided.

### 3. Context
Include:
- Status quo and goals  
- Requirements and *why* we need them  
- Business impact and risks of not deciding  
- Any organisational impact  

### 4. Options Considered
For each option provide:
- Short description  
- **Consequences** (positive and negative trade-offs)  

Requirements:
- Include every option from the notes, and always **“Do nothing.”**  
- Aim for **at least three** options. If the notes contain fewer, add realistic alternatives and mark each one *Proposed, not in the notes*  

### 5. Decision
- Justification based on trade-offs  
- Why this option is best now  
- Constraints or follow-up actions  

### 6. Stakeholders to Consult
List which teams/roles may be affected.

## STYLE
- First-person plural (“We decide…”, “We are…”)  
- Concise but complete  
- Use bullet points and tables where helpful  
- **Do not invent requirements** — only derive from input  
- Be explicit and structured  

## OUTPUT
- If the repository already has ADRs, save the new one next to them and follow their file naming and numbering.  
- Otherwise save it as `docs/adr/NNNN-<short-title>.md`, starting at `0001`.  
- Tell the user the path and which options you proposed yourself.  
