# Contributing to GCAT Skills

This repository contains reusable skills for DeepSeek Harness agents working on GCAT projects.

---

## 📖 For Team Members: Using Existing Skills

### How to Use a Skill in Your Work

**Example:** You need to integrate Akunding API for the Shop

1. **Ask the agent explicitly:**
   ```
   "Use the api-research-and-planning skill to research and plan Akunding API integration"
   ```

2. **Or reference in your request:**
   ```
   "Research the Akunding API (use api-research-and-planning skill):
    - Analyze their API spec
    - Create a GitHub issue roadmap
    - Document the flow"
   ```

3. **The agent will:**
   - Load the skill from memory
   - Follow the documented workflow
   - Create GitHub issues
   - Return documentation

### Available Skills

#### 1. `api-research-and-planning` (v1.0)
**Location:** [`skills/api-research-and-planning/`](./skills/api-research-and-planning/)

**When to Use:**
- Integrating a new payment gateway (Stripe, 2Checkout, etc.)
- Adding supplier APIs (Akunding, AIX Store, etc.)
- Integrating third-party services (messaging, analytics, etc.)

**What It Does:**
- 🔍 Researches official API documentation
- 📊 Analyzes specifications and compares versions
- 🎨 Designs payment/data flows
- 📝 Creates GitHub issues with dependencies
- 📚 Generates documentation

**Output:**
- 5+ GitHub issues (linked with dependencies)
- Flow diagrams
- Integration documentation
- Ready for implementation

**Time:** 3-4 hours per integration

**Example Usage:**
```
"Use api-research-and-planning skill for Akunding API integration:
 1. Research their API docs
 2. Compare with existing integrations
 3. Design the payment flow
 4. Create GitHub issues for implementation"
```

---

## 🛠️ For Contributors: Adding New Skills

### Skill Creation Checklist

1. **Plan your skill**
   - What problem does it solve?
   - When should it be used?
   - What's the workflow?
   - Who needs this?

2. **Create the directory structure**
   ```
   skills/[skill-name]/
   ├── SKILL.md              # Main documentation
   ├── checklist.md          # Step-by-step guide
   ├── examples/
   │   ├── example-1.md      # Real usage example
   │   └── example-2.md      # Another example
   └── templates/            # Boilerplate files (optional)
       └── template-1.txt
   ```

3. **Write SKILL.md**
   - **Overview:** What is this skill?
   - **Use When:** Specific scenarios
   - **Goals:** What will be accomplished
   - **Workflow:** Step-by-step process (usually 4-7 phases)
   - **Real Example:** Show it working
   - **Resources:** Links and references
   - **FAQ:** Common questions

   See: [`skills/api-research-and-planning/SKILL.md`](./skills/api-research-and-planning/SKILL.md)

4. **Write checklist.md**
   - Checkboxes for each step
   - Success criteria
   - Deliverables
   - Time estimate
   - Difficulty level

   See: [`skills/api-research-and-planning/checklist.md`](./skills/api-research-and-planning/checklist.md)

5. **Add examples/**
   - At least one real example
   - Annotate with explanations
   - Show inputs and outputs
   - Document lessons learned

   See: [`skills/api-research-and-planning/examples/packpay-v3-integration.md`](./skills/api-research-and-planning/examples/packpay-v3-integration.md)

6. **Submit a Pull Request**
   - Branch name: `skill/skill-name`
   - PR title: `feat: Add [skill-name] skill`
   - Description: Explain what this skill does
   - Link any related issues

7. **Code Review**
   - GCAT leadership reviews
   - Provide feedback
   - Iterate
   - Merge when approved

---

### Skill Template (Copy This)

```markdown
# Skill: [Skill Name]

**Version:** 1.0
**Author:** [Your Name]
**Last Updated:** [Date]
**Category:** [Category]

---

## 📋 Overview

[One paragraph describing what this skill does]

**Use this skill when:**
- Scenario 1
- Scenario 2
- Scenario 3

---

## 🎯 Skill Goals

✅ Goal 1
✅ Goal 2
✅ Goal 3

---

## 🔄 Workflow (N Phases)

### Phase 1: [Phase Name]

**Goal:** [What to accomplish]

**Steps:**
1. Step 1
2. Step 2
3. Step 3

**Key Questions:**
- Question 1?
- Question 2?

**Deliverable:** [What you produce]

---

[Repeat for other phases]

---

## ✅ Checklist for Using This Skill

- [ ] Phase 1 completed
- [ ] Phase 2 completed
- [ ] etc.

---

## 📚 Resources

- [Link 1]
- [Link 2]

---

## 💬 Questions?

For clarifications: open an issue with tag `skill-feedback`
```

---

## 📋 Current Skills by Category

### Integration & Planning
- **api-research-and-planning** (v1.0) - Research, analyze, and plan API integrations

### Planned Skills (TODO)
- **documentation-and-guides** - Write developer guides and READMEs
- **github-issue-creation** - Create well-structured GitHub issues
- **code-review-and-standards** - Ensure code follows GCAT standards
- **testing-and-validation** - Write and run tests
- **deployment-and-monitoring** - Deploy and monitor applications

---

## 🔄 Workflow: From Request to Implementation

```
┌─────────────────────────────────────────────────┐
│  1. Team Member Makes Request                   │
│     "Integrate [API] using api-research-... skill"
└──────────────┬──────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────┐
│  2. Agent Loads Skill from Memory               │
│     - SKILL.md (overview & workflow)            │
│     - checklist.md (step-by-step guide)         │
│     - examples/ (reference implementations)     │
└──────────────┬──────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────┐
│  3. Agent Executes Skill (5 Phases)             │
│     - Research                                  │
│     - Analysis                                  │
│     - Flow Design                               │
│     - GitHub Issues                             │
│     - Documentation                             │
└──────────────┬──────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────┐
│  4. Deliverables Ready                          │
│     - GitHub Issues (with dependencies)         │
│     - Documentation                             │
│     - Flow diagrams                             │
│     - Ready for implementation                  │
└─────────────────────────────────────────────────┘
```

---

## 📚 Documentation Standards

### File Naming
- Skills directory: `skills/[kebab-case-name]/`
- Main doc: `SKILL.md`
- Checklist: `checklist.md`
- Examples: `examples/[example-name].md`

### Markdown Format
- Use headers: `#` (title), `##` (section), `###` (subsection)
- Use lists for steps: `-` (bullet), `1.` (numbered)
- Use code blocks: ` ``` ` with language specified
- Use tables for comparisons
- Use emojis for visual clarity (but sparingly)

### Example Structure
```markdown
# Skill: [Name]

**Version:** X.Y  
**Author:** Name  
**Category:** Category  

## Overview
[Description]

## When to Use
- Use case 1
- Use case 2

## Goals
✅ Goal 1  
✅ Goal 2  

## Workflow
### Phase 1: Name
[Steps and deliverables]

## Checklist
- [ ] Item 1
- [ ] Item 2

## Resources
- [Link](url)
```

---

## 🎓 Examples from GCAT

### Real Example: PackPay Integration
See: [`examples/packpay-v3-integration.md`](./skills/api-research-and-planning/examples/packpay-v3-integration.md)

This example shows:
- How the skill was applied
- Real GitHub issues created
- Actual flow diagrams
- Lessons learned
- Time spent
- Metrics

---

## 📞 Questions or Feedback?

1. **For skill usage issues:** Open an issue with label `skill-usage`
2. **For skill improvements:** Open an issue with label `skill-feedback`
3. **For new skill proposals:** Open an issue with label `skill-proposal`
4. **For bugs:** Open an issue with label `bug`

---

## 🚀 Getting Started

1. **Browse existing skills:** [`skills/`](./skills/)
2. **Read a full example:** [`api-research-and-planning/SKILL.md`](./skills/api-research-and-planning/SKILL.md)
3. **Follow the checklist:** [`api-research-and-planning/checklist.md`](./skills/api-research-and-planning/checklist.md)
4. **Request a skill:** Mention it in your task description to the agent

---

**Happy Skilling! 🎯**
