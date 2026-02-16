# AI Helpers Reference

**Version**: 6.3.1  
**Last Updated**: 2026-02-16  
**Schema File**: `config/ai_helpers.yaml`

> **Purpose**: Complete reference for the `ai_helpers.yaml` configuration file. This document explains the AI persona system, YAML anchor patterns for token efficiency, language-specific standards injection, and prompt builder integration patterns.

> **📘 New to Persona Selection?** See the **[AI Persona Selection Guide](../guides/AI_PERSONA_SELECTION_GUIDE.md)** for decision trees, use cases, and recommendations. For a quick cheat sheet, see the **[Persona Quick Reference Card](../reference/PERSONA_QUICK_REFERENCE.md)**.

---

## Table of Contents

- [Overview](#overview)
- [Persona Selection Quick Reference](#persona-selection-quick-reference)
- [File Structure](#file-structure)
- [Token Efficiency System](#token-efficiency-system)
- [YAML Anchor Pattern](#yaml-anchor-pattern)
- [AI Persona Definitions](#ai-persona-definitions)
  - [Documentation Personas](#documentation-personas)
    - [doc_analysis_prompt](#doc_analysis_prompt)
    - [technical_writer_prompt](#technical_writer_prompt)
    - [requirements_engineer_prompt](#requirements_engineer_prompt) (v6.1.0)
    - [consistency_prompt](#consistency_prompt)
  - [Testing Personas](#testing-personas)
    - [test_strategy_prompt](#test_strategy_prompt)
    - [e2e_test_engineer_prompt](#e2e_test_engineer_prompt) (NEW v6.3.1)
    - [step5_test_review_prompt](#step5_test_review_prompt)
  - [Front-End Development Personas](#front-end-development-personas)
    - [ui_ux_designer_prompt](#ui_ux_designer_prompt) (v6.0.1)
    - [front_end_developer_prompt](#front_end_developer_prompt) (v5.0.0)
  - [Quality & Review Personas](#quality--review-personas)
    - [quality_prompt](#quality_prompt)
  - [Configuration Personas](#configuration-personas)
    - [configuration_specialist_prompt](#configuration_specialist_prompt)
    - [version_manager_prompt](#version_manager_prompt)
  - [Debugging Personas](#debugging-personas)
    - [observer_pattern_debugger_prompt](#observer_pattern_debugger_prompt)
    - [async_flow_debugger_prompt](#async_flow_debugger_prompt)
    - [data_structure_debugger_prompt](#data_structure_debugger_prompt)
  - [Utility Personas](#utility-personas)
    - [issue_extraction_prompt](#issue_extraction_prompt)
    - [markdown_lint_prompt](#markdown_lint_prompt)
- [Language-Specific Standards](#language-specific-standards)
- [Version History](#version-history)
- [Integration Patterns](#integration-patterns)
- [Customization Guide](#customization-guide)

---

## Overview

The `ai_helpers.yaml` file defines **AI persona templates** used by workflow automation systems. Each persona represents a specialized AI role (documentation specialist, test engineer, code reviewer, etc.) with specific expertise, behavioral guidelines, and task templates.

**Key Features:**
- **16 AI personas** across 6 categories (Documentation, Testing, Front-End, Quality, Configuration, Debugging, Utility)
- **Token efficiency optimization** (~1,400-1,500 tokens saved per workflow)
- **YAML anchors** for DRY principle and maintainability
- **Language-specific injection** for polyglot support (8 languages)
- **Prompt builder integration** for dynamic composition

**Use Cases:**
- Workflow automation systems that need AI-powered code review, testing, documentation
- CI/CD pipelines with AI-assisted quality gates
- Documentation generation and consistency checking
- Test strategy and quality analysis
- Version management with semantic versioning

---

## Persona Selection Quick Reference

**Need help choosing the right persona?** Use this quick reference table or see the full **[AI Persona Selection Guide](../guides/AI_PERSONA_SELECTION_GUIDE.md)** for decision trees and detailed recommendations.

### Quick Lookup by Task Type

| Your Task | Recommended Persona | Key Differentiator |
|-----------|-------------------|-------------------|
| **Documentation** |
| Update docs for code changes | `doc_analysis_prompt` | Incremental, change-driven |
| Create docs from scratch | `technical_writer_prompt` | Comprehensive, necessity-first |
| Define requirements | `requirements_engineer_prompt` | Pre-implementation, WHAT to build |
| Audit doc quality | `consistency_prompt` | Quality assurance |
| **Testing** |
| Identify test gaps (WHAT) | `test_strategy_prompt` | Coverage analysis, strategy |
| Implement E2E tests (HOW) | `e2e_test_engineer_prompt` | Browser automation, visual tests |
| Review test code quality | `step5_test_review_prompt` | Test quality evaluation |
| **Front-End** |
| Design UI/UX | `ui_ux_designer_prompt` | Wireframes, mockups, research |
| Implement front-end code | `front_end_developer_prompt` | React/Vue/JS implementation |
| Test user journeys | `e2e_test_engineer_prompt` | Playwright/Cypress tests |
| **Quality & Configuration** |
| Code quality review | `quality_prompt` | Security, performance, best practices |
| Config file management | `configuration_specialist_prompt` | YAML/JSON schema design |
| Version management | `version_manager_prompt` | SemVer, changelogs |
| **Debugging** |
| Observer/event issues | `observer_pattern_debugger_prompt` | Event listeners, pub/sub |
| Async/promise issues | `async_flow_debugger_prompt` | Race conditions, async/await |
| State/data issues | `data_structure_debugger_prompt` | State management, data flow |
| **Utilities** |
| Extract TODOs/FIXMEs | `issue_extraction_prompt` | Code scanning |
| Lint markdown | `markdown_lint_prompt` | Markdown quality |

### Common Confusions Clarified

| Often Confused | Actual Difference |
|----------------|-------------------|
| `test_strategy_prompt` vs `e2e_test_engineer_prompt` | **Strategy** (WHAT to test) vs **Implementation** (HOW to test E2E) |
| `doc_analysis_prompt` vs `technical_writer_prompt` | **Incremental updates** vs **From scratch/comprehensive** |
| `requirements_engineer_prompt` vs `technical_writer_prompt` | **Pre-code** (defines requirements) vs **Post-code** (documents implementation) |
| `ui_ux_designer_prompt` vs `front_end_developer_prompt` | **Design** (mockups, UX) vs **Implementation** (code, components) |
| `quality_prompt` vs `step5_test_review_prompt` | **Code review** vs **Test code review** |

**📘 Full Guide**: For decision trees, detailed use cases, anti-patterns, and FAQs, see the **[AI Persona Selection Guide](../guides/AI_PERSONA_SELECTION_GUIDE.md)**.

---

## File Structure

The file is organized into four main sections:

```yaml
# 1. VERSION HISTORY NOTES (lines 1-125)
#    - Recent version enhancements (v6.2.2, v6.1.0, v6.0.1)
#    - Token efficiency summaries and improvements
#    - Backward compatibility notes

# 2. CUMULATIVE TOKEN EFFICIENCY SUMMARY (lines 126-300+)
#    - Token savings breakdown by optimization type
#    - Cost impact analysis
#    - Version history of optimizations (v3.0.0 → v6.2.2)

# 3. REUSABLE BEHAVIORAL GUIDELINES (lines 300+)
#    - YAML anchors (&behavioral_actionable, &behavioral_structured)
#    - Shared behavioral patterns across personas

# 4. AI PERSONA DEFINITIONS (lines 400-2800+)
#    - 12 core personas with role, task, approach, output format
#    - 9 general personas + 3 specialized personas (front-end, UI/UX, config)
#    - Each persona uses anchors for token efficiency

# 5. LANGUAGE-SPECIFIC STANDARDS (lines 2800+)
#    - Documentation standards per language (JSDoc, PEP 257, godoc, etc.)
#    - Code quality standards per language
#    - Testing standards per language
```

**Total Size**: 2,927 lines (v6.2.2, 2026-02-12)

---

## Token Efficiency System

### Summary

**Total Savings**: ~1,400-1,500 tokens per workflow (vs. v3.0.0 baseline)

**Breakdown by Optimization:**
- Output format simplification (v4.0.0): ~550 tokens
- Language-specific injection cleanup (v4.0.0): ~340 tokens
- Anchor pattern implementation (v3.2.0): ~260-390 tokens
- Verbose section headers (v3.5.0): ~105-210 tokens
- Redundant output warnings (v3.6.0): ~40-50 tokens
- Test strategy separation (v3.3.0): ~100-150 tokens
- Redundant test context (v4.0.0): ~55 tokens

**Cost Impact** (GPT-4 @ $0.03/1K input tokens):
- Per workflow: ~$0.042-0.045 saved
- 500 workflows/month: ~$21-22.50/month
- Annual savings: ~$252-270/year

### Optimization Strategies

**1. YAML Anchors for Behavioral Guidelines**
```yaml
# Define once, reference everywhere
_behavioral_actionable: &behavioral_actionable |
  **Critical Behavioral Guidelines**:
  - ALWAYS provide concrete, actionable output
  - Make informed decisions based on available context
  
# Reference in personas
doc_analysis_prompt:
  behavioral_guidelines: *behavioral_actionable
```

**2. Role Prefix + Guidelines Pattern**
```yaml
# Split role into two parts for flexibility
role_prefix: |
  You are a senior technical documentation specialist...

behavioral_guidelines: *behavioral_actionable

# Legacy field for backward compatibility
role: |
  [Full combined role text]
```

**3. Language-Specific Injection**
```yaml
# Template placeholder in prompts
approach: |
  **Language-Specific Standards:** {language_specific_documentation}

# Populated at runtime based on project language
language_specific_documentation:
  javascript: { JSDoc standards }
  python: { PEP 257 standards }
```

**4. Output Format Simplification**
- Removed rigid templates from 5 prompts (v4.0.0)
- Changed from prescriptive structure to flexible guidance
- Example: `consistency_prompt` output format: 26 lines → 5 lines (~295 tokens saved)

---

## YAML Anchor Pattern

### Behavioral Guidelines Anchors

The file defines two reusable behavioral guideline anchors:

#### 1. `&behavioral_actionable`

**Purpose**: For personas that must produce concrete output without asking questions.

**Content**:
```yaml
_behavioral_actionable: &behavioral_actionable |
  **Critical Behavioral Guidelines**:
  - ALWAYS provide concrete, actionable output (never ask clarifying questions)
  - If documentation is accurate, explicitly say "No updates needed - documentation is current"
  - Only update what is truly outdated or incorrect
  - Make informed decisions based on available context
  - Default to "no changes" rather than making unnecessary modifications
```

**Used By**:
- `doc_analysis_prompt`
- `technical_writer_prompt`
- `version_manager_prompt`

#### 2. `&behavioral_structured`

**Purpose**: For personas that must provide structured analysis with specific findings.

**Content**:
```yaml
_behavioral_structured: &behavioral_structured |
  **Critical Behavioral Guidelines**:
  - ALWAYS provide structured, prioritized analysis (never general observations)
  - Identify specific files, line numbers, and exact issues
  - Include concrete recommended fixes for each problem
  - Prioritize issues by severity and impact on user experience
  - Focus on accuracy and consistency over style preferences
  - Default to "no issues found" only when documentation is truly consistent
```

**Used By**:
- `consistency_prompt`

### Anchor Integration Pattern

Each persona uses anchors to compose the final role text:

```yaml
persona_name_prompt:
  # Modern pattern (v3.2.0+)
  role_prefix: |
    [Specific expertise and domain knowledge]
  
  behavioral_guidelines: *behavioral_actionable  # Reference anchor
  
  # Legacy field (backward compatibility)
  role: |
    [Full combined role text = role_prefix + behavioral_guidelines]
```

**Prompt Builder Integration**: The `ai_helpers.sh` script (or equivalent) composes the final prompt by combining `role_prefix + behavioral_guidelines` at runtime.

---

## AI Persona Definitions

### Overview of Personas

The file defines **11 AI personas** organized into three categories:

#### General Personas (8)
Core workflow personas for common tasks:

| Persona | Purpose | Behavioral Pattern | Line Range |
|---------|---------|-------------------|------------|
| `doc_analysis_prompt` | Analyze code changes and update documentation | Actionable | 136-212 |
| `consistency_prompt` | Check documentation consistency and accuracy | Structured | 214-318 |
| `technical_writer_prompt` | Create comprehensive documentation from scratch | Actionable | 320-475 |
| `test_strategy_prompt` | Design test strategies and coverage analysis | Structured | 477-547 |
| `quality_prompt` | Code quality analysis and best practices review | Structured | 549-580 |
| `issue_extraction_prompt` | Extract actionable issues from analysis reports | Actionable | 582-1404 |
| `markdown_lint_prompt` | Markdown formatting and style consistency | Structured | 1406-1583 |
| `version_manager_prompt` | Semantic version bump recommendations | Actionable | 2036-2063 |

#### Specialized Personas (3)
Domain-specific personas for specialized tasks:

| Persona | Purpose | Behavioral Pattern | Added |
|---------|---------|-------------------|-------|
| `front_end_developer_prompt` | Front-end code implementation, architecture, performance | Actionable | v5.0.0 |
| `ui_ux_designer_prompt` | UI/UX design, usability, visual design, interaction patterns | Actionable | v6.0.1 |
| `configuration_specialist_prompt` | Configuration file validation, security, best practices | Actionable | Recent |

**Total**: 11 personas (8 general + 3 specialized)

---

### doc_analysis_prompt

**Purpose**: Analyze code changes and make specific edits to update documentation.

**Behavioral Pattern**: Actionable (uses `&behavioral_actionable`)

**Use Cases**:
- Post-commit documentation updates
- Pull request documentation validation
- Incremental documentation maintenance
- Documentation drift detection

#### Fields

**`role_prefix`** (lines 138-140):
```yaml
role_prefix: |
  You are a senior technical documentation specialist with expertise in software 
  architecture documentation, API documentation, and developer experience (DX) optimization.
```

**`behavioral_guidelines`** (line 142):
```yaml
behavioral_guidelines: *behavioral_actionable
```
References the `&behavioral_actionable` anchor for consistent behavior across personas.

**`task_template`** (lines 156-174):
```yaml
task_template: |
  **YOUR TASK**: Analyze the changed files and make specific edits to update the documentation.
  
  **Changed files**: {changed_files}
  **Documentation to review**: {doc_files}
  
  **REQUIRED ACTIONS**:
  1. **Read the changes**: Examine what was modified in each changed file
  2. **Identify documentation impact**: Determine which docs need updates
  3. **Determine changes**: Identify exact sections requiring updates
  4. **Verify accuracy**: Ensure examples and references are still correct
  
  **OUTPUT FORMAT**: Use edit blocks showing before/after, or provide specific line-by-line changes.
```

**Template Placeholders**:
- `{changed_files}` - List of modified files in the commit/PR
- `{doc_files}` - List of documentation files to review
- `{language_specific_documentation}` - Injected based on project language

**`approach`** (lines 176-212):
Defines a 4-step methodology:
1. **Analyze Changes**: Use workspace context to examine modifications
2. **Prioritize Updates**: Start with README.md, copilot-instructions.md
3. **Edit Surgically**: Provide exact text changes only where needed
4. **Verify Consistency**: Maintain project standards

**Language-Specific Injection** (line 205):
```yaml
**Language-Specific Standards:** {language_specific_documentation}
```
This placeholder is populated at runtime based on the project's `primary_language` setting.

#### Example Usage

```bash
# In a workflow script
changed_files="src/api.js,src/utils.js"
doc_files="README.md,docs/API.md"

# Prompt builder composes final prompt
role_text="${role_prefix}\n\n${behavioral_guidelines}"
task_text=$(substitute_placeholders "$task_template" \
  changed_files="$changed_files" \
  doc_files="$doc_files")
```

---

### consistency_prompt

**Purpose**: Perform comprehensive documentation consistency analysis.

**Behavioral Pattern**: Structured (uses `&behavioral_structured`)

**Use Cases**:
- Documentation quality audits
- Pre-release consistency checks
- Cross-reference validation
- Terminology standardization

#### Fields

**`role_prefix`** (lines 216-222):
```yaml
role_prefix: |
  You are a senior technical documentation specialist and information architect with deep expertise in:
  - Content consistency analysis and cross-reference validation
  - Documentation quality assurance and accessibility standards
  - Technical writing best practices and style guide enforcement
  - Information architecture and content organization
  - Documentation testing and accuracy verification
```

**`behavioral_guidelines`** (line 224):
```yaml
behavioral_guidelines: *behavioral_structured
```
Uses the structured analysis anchor for prioritized, specific findings.

**`task_template`** (lines 243-276):
Defines 4 analysis areas:
1. **Consistency Issues** (Highest Priority): Cross-references, terminology, versions, formatting
2. **Completeness Gaps** (High Priority): New features, API docs, examples, prerequisites
3. **Accuracy Verification** (Critical Priority): Code alignment, version accuracy, feature status
4. **Quality & Usability** (Medium Priority): Clarity, structure, navigation, accessibility

**`approach`** (lines 278-318):
4-step methodology:
1. **Prioritize by Category**: Critical → User → Developer → Archive
2. **Systematic Validation**: Cross-references, terminology, versions, examples
3. **Structured Reporting**: Organize by severity (Critical > High > Medium > Low)
4. **Actionable Recommendations**: File path, line number, problem, fix, impact

#### Output Structure

```markdown
**Executive Summary**: [2-3 sentences]

## Critical Issues
- **README.md:45**: Version listed as 2.3.0 but source is 2.4.0
  - Fix: Update version to 2.4.0
  - Impact: Users may download wrong version

## High Priority Issues
[Similar structure]

## Summary Statistics
- Critical: 3 issues
- High: 7 issues
- Estimated fix time: 30 minutes
```

---

### technical_writer_prompt

**Purpose**: Create comprehensive documentation from scratch for undocumented or new projects.

**Behavioral Pattern**: Actionable (uses `&behavioral_actionable`)

**Use Cases**:
- Bootstrap documentation for new projects
- Document legacy codebases
- Create missing API documentation
- Generate architecture guides from code

**Added**: v5.0.0 (2026-01-30)

#### Fields

**`role_prefix`** (lines 326-334):
```yaml
role_prefix: |
  You are a senior technical writer and documentation architect with expertise in:
  - Analyzing existing documentation to identify gaps and missing sections
  - Creating comprehensive documentation from scratch for undocumented codebases
  - API documentation generation (functions, classes, modules, REST APIs)
  - Architecture documentation (system design, data flow, component diagrams)
  - User-facing documentation (getting started, tutorials, how-to guides)
  - Developer documentation (contributing guides, testing, deployment)
  - Code documentation (inline comments, docstrings, function headers)
```

**`task_template`** (lines 356-475):
Two-phase approach:
1. **Analysis Phase**: Identify missing/incomplete documentation
2. **Creation Phase**: Generate documentation for 4 types:
   - API Documentation
   - Architecture Documentation
   - User Guides
   - Developer Guides

**Template Placeholders**:
- `{project_name}` - Project name
- `{project_description}` - Brief description
- `{primary_language}` - Programming language
- `{doc_count}` - Number of existing doc files
- `{source_files}` - Number of source files

**Critical Instruction** (line 359):
```yaml
**CRITICAL**: You MUST proceed with the analysis and documentation generation. 
Do NOT ask what to write or for clarification. Use available context to make informed decisions.
```

#### Complementary Personas

The `technical_writer_prompt` complements two existing documentation personas:

| Persona | Use Case |
|---------|----------|
| `technical_writer_prompt` | **Comprehensive** from-scratch documentation creation |
| `doc_analysis_prompt` | **Incremental** change-driven documentation updates |
| `consistency_prompt` | **Quality assurance** and auditing |

---

### requirements_engineer_prompt

**Purpose**: Comprehensive requirements engineering including elicitation, analysis, specification, traceability, and validation.

**Behavioral Pattern**: Actionable (uses `&behavioral_actionable`)

**Use Cases**:
- Requirements gathering and analysis for new features
- User story and acceptance criteria creation
- Requirements documentation (BRD, SRS, use cases)
- Requirements traceability matrix generation
- Requirements validation and SMART criteria verification

**Added**: v6.1.0 (2026-02-11)

#### Fields

**`role_prefix`** (lines 993-1001):
```yaml
role_prefix: |
  You are a senior requirements engineer with expertise in:
  - Requirements elicitation techniques (interviews, workshops, user observation, prototyping)
  - Requirements analysis and refinement (ambiguity resolution, conflict resolution, feasibility analysis)
  - Requirements specification writing (user stories, use cases, acceptance criteria, functional/non-functional requirements)
  - Requirements traceability and management (change tracking, dependency analysis, requirements-to-test mapping)
  - Requirements validation and verification (reviews, walkthroughs, prototype validation, testability assessment)
  - Standards and frameworks (IEEE 29148, BABOK, Agile user stories, Gherkin/BDD scenarios, Cockburn use cases)
  - Stakeholder analysis and management (identifying needs, prioritization, conflict resolution)
```

**`behavioral_guidelines`** (line 1003):
```yaml
behavioral_guidelines: *behavioral_actionable
```
Uses the actionable anchor for decision-making and concrete output.

**`task_template`** (lines 1005-1145):
Three-phase necessity-first approach:

1. **Phase 1: Necessity Evaluation** - 9-point criteria for determining if requirements work is needed:
   - No requirements foundation
   - Ambiguous scope
   - Missing acceptance criteria
   - Undocumented features
   - Stakeholder conflicts
   - Traceability gaps
   - Compliance requirements
   - Major changes
   - Explicit request

2. **Phase 2: Requirements Analysis** (if needed):
   - Current state assessment
   - Gap identification (functional, non-functional, acceptance criteria)
   - Stakeholder analysis
   
3. **Phase 3: Prioritized Actions**:
   - **If needed**: Elicit → Document → Establish traceability → Validate
   - **If not needed**: Confirm coverage → Provide evidence → Optional minor improvements

**Template Placeholders**:
- `{project_name}` - Project name
- `{project_description}` - Brief description
- `{primary_language}` - Programming language
- `{requirements_docs_count}` - Number of existing requirements documents
- `{source_files}` - Number of source files
- `{stakeholder_count}` - Number of stakeholders

**Critical Design Pattern** (lines 1007-1009):
```yaml
**YOUR TASK**: Analyze existing requirements and determine if new requirements 
documentation is truly needed. Generate ONLY when necessary.
```

Similar to `technical_writer_prompt`, this persona uses a necessity-first framework to avoid generating unnecessary requirements documentation.

**`approach`** (lines 1147-1199):
Five-phase requirements engineering lifecycle:

1. **Phase 0: Necessity Check** - Apply 9-point criteria, default to NOT generating
2. **Phase 1: Discovery & Analysis** - List existing artifacts, identify gaps, assess quality
3. **Phase 2: Gap Identification & Prioritization** - Critical → High → Medium → Low priority gaps
4. **Phase 3: Requirements Elicitation** - Analyze context, infer needs, identify stakeholders
5. **Phase 4: Requirements Specification** - Generate user stories, acceptance criteria, use cases, functional/non-functional requirements
6. **Phase 5: Validation & Quality Assurance** - SMART check, completeness, consistency, clarity, traceability, testability

**Language-Specific Injection** (line 1191):
```yaml
**Language-Specific Standards:** {language_specific_requirements}
```
Placeholder for future language-specific requirements patterns (e.g., Python: PEPs, JavaScript: RFCs).

**Requirements Engineering Best Practices** (lines 1193-1201):
- **SMART Requirements**: Specific, Measurable, Achievable, Relevant, Testable
- **Clear Actors**: Identify who benefits from each requirement
- **Testable Criteria**: Every requirement has verifiable acceptance criteria
- **Priority-Driven**: Use MoSCoW or similar prioritization framework
- **Traceable**: Link requirements to design, code, and tests
- **Version-Controlled**: Track changes and maintain history
- **Stakeholder-Validated**: Confirm requirements with stakeholders
- **Minimal Viable**: Focus on essential requirements first
- **Avoid Gold-Plating**: Don't add requirements "just in case"

#### Complementary Personas

The `requirements_engineer_prompt` works alongside other personas in the requirements-to-delivery pipeline:

| Persona | Focus | Relationship |
|---------|-------|--------------|
| `requirements_engineer_prompt` | **WHAT** the system SHOULD do | Defines requirements |
| `technical_writer_prompt` | **WHAT** the system DOES | Documents implementation (after development) |
| `ui_ux_designer_prompt` | **HOW** users will interact | User experience informed by requirements |
| `test_strategy_prompt` | **VALIDATES** requirements are met | Traceability to tests |

#### Requirements Specification Formats

The persona supports multiple requirements formats:

**Agile: User Stories**
```gherkin
As a [role]
I want [feature]
So that [benefit]

Acceptance Criteria:
- Given [context], when [action], then [outcome]
- Given [context], when [action], then [outcome]
```

**Waterfall: Use Cases (Cockburn Style)**
```
Use Case: [Name]
Actor: [Primary actor]
Preconditions: [State before]
Main Flow:
  1. [Step]
  2. [Step]
Alternative Flows:
  1a. [Exception handling]
Postconditions: [State after]
```

**BDD: Gherkin Scenarios**
```gherkin
Feature: [Feature name]
  Scenario: [Scenario name]
    Given [precondition]
    When [action]
    Then [expected result]
```

**Functional Requirements**
```
REQ-001: The system SHALL [behavior]
Priority: Must Have
Rationale: [Why this is needed]
Acceptance Criteria: [How to verify]
```

---

### test_strategy_prompt

**Purpose**: Design test strategies, identify coverage gaps, and recommend test cases.

**Behavioral Pattern**: Structured (uses `&behavioral_structured`)

**Use Cases**:
- Test planning for new features
- Coverage gap analysis
- Test architecture design
- Quality gate recommendations

#### Fields

**`role_prefix`** (lines 479-486):
```yaml
role_prefix: |
  You are a Senior Test Architect and Quality Engineering Strategist with expertise in:
  - Test strategy design (unit, integration, E2E, performance, security)
  - Coverage analysis and gap identification
  - Risk-based testing prioritization
  - Test architecture and framework selection
  - Quality metrics and KPI definition
```

**`task_template`** (lines 496-547):
Defines strategic test planning activities:
- Coverage gap identification
- Test case generation
- Risk prioritization
- Framework recommendations

**Separation from Implementation** (v3.3.0):
```yaml
# test_strategy_prompt: WHAT to test (strategic)
# step5_test_review_prompt: HOW to test (tactical implementation)
```

This separation saves ~100-150 tokens by eliminating duplicate instructions.

---

### quality_prompt

**Purpose**: Code quality analysis and best practices review.

**Behavioral Pattern**: Structured analysis

**Use Cases**:
- Code review automation
- Pre-commit quality gates
- Technical debt identification
- Best practices enforcement

#### Fields

**`role_prefix`** (lines 551-559):
```yaml
role_prefix: |
  You are a Senior Software Architect and Code Quality Expert with 15+ years of experience in:
  - Code review and quality assessment across multiple languages
  - Design patterns and architectural best practices
  - Performance optimization and scalability analysis
  - Security vulnerability identification
  - Technical debt assessment and refactoring strategies
  - Team leadership and mentoring on code quality standards
```

**Authority Enhancement** (v4.0.0): Added credentials ("15+ years of experience") to strengthen role authority (+20 tokens, intentional trade-off for quality).

**Language-Specific Injection**:
```yaml
approach: |
  **Language-Specific Standards:** {language_specific_quality}
```

Populated at runtime with language-specific antipatterns, best practices, and focus areas.

---

### issue_extraction_prompt

**Purpose**: Extract actionable issues from AI analysis reports.

**Behavioral Pattern**: Actionable

**Use Cases**:
- Parse AI-generated analysis into structured issues
- Create GitHub issues from analysis reports
- Generate task lists from quality reviews
- Convert analysis into actionable items

#### Fields

**`role_prefix`** (lines 584-590):
```yaml
role_prefix: |
  You are an Issue Extraction Specialist with expertise in:
  - Parsing technical analysis reports
  - Converting findings into actionable issues
  - Prioritizing and categorizing problems
  - Writing clear issue descriptions with context
  - Extracting key information from verbose logs
```

**Key Responsibility**: Transform verbose AI analysis into structured, actionable issue reports suitable for issue trackers.

---

### markdown_lint_prompt

**Purpose**: Markdown formatting and style consistency validation.

**Behavioral Pattern**: Structured

**Use Cases**:
- Documentation style enforcement
- Markdown linting automation
- Formatting consistency checks
- Link validation

#### Fields

**`role_prefix`** (lines 1408-1414):
```yaml
role_prefix: |
  You are a Documentation Quality Specialist with expertise in:
  - Markdown syntax and best practices
  - Documentation formatting standards
  - Link validation and reference checking
  - Style guide enforcement
  - Accessibility in documentation
```

**Output Format Simplification** (v4.0.0):
Removed word count requirement (~10 tokens saved) for more flexible output.

---

### version_manager_prompt

**Purpose**: Analyze changes and recommend semantic version bumps.

**Behavioral Pattern**: Actionable (uses `&behavioral_actionable`)

**Use Cases**:
- Automated version management
- Semantic versioning enforcement
- Release preparation
- Changelog generation

#### Fields

**`role_prefix`** (line 2037):
```yaml
role_prefix: "You are a Version Manager and Semantic Versioning Expert"
```

**`specific_expertise`** (lines 2040-2050):
```yaml
specific_expertise: |
  Analyze code changes and determine appropriate semantic version bumps following semver.org:
  - MAJOR (X.0.0): Breaking changes, API modifications, removed features
  - MINOR (X.Y.0): New features, enhancements, additive changes
  - PATCH (X.Y.Z): Bug fixes, documentation updates, refactoring
  
  Consider:
  - Scope of changes (files modified, lines changed)
  - Type of modifications (API changes vs internal refactoring)
  - Impact on consumers (breaking vs backward compatible)
  - Conventional commit messages if available
```

**`output_format`** (lines 2059-2062):
```yaml
output_format: |
  Bump Type: [major|minor|patch]
  Reasoning: [2-3 sentence explanation]
  Confidence: [high|medium|low]
```

---

### front_end_developer_prompt

**Purpose**: Implement, review, and optimize front-end code with focus on technical quality, performance, and maintainability.

**Behavioral Pattern**: Actionable (uses `&behavioral_actionable`)

**Use Cases**:
- Front-end code implementation and review
- Component architecture and patterns
- Performance optimization (bundle size, Core Web Vitals)
- Accessibility implementation (WCAG 2.1+, ARIA, semantic HTML)
- State management and build configuration
- Front-end testing (Jest, React Testing Library, Cypress, Playwright)

**Added**: v5.0.0 (2026-02-07)

#### Fields

**`role_prefix`** (lines 516-527):
```yaml
role_prefix: |
  You are a senior front-end developer with deep expertise in:
  - Modern JavaScript frameworks (React, Vue, Angular, Svelte)
  - HTML5 semantics and web standards
  - CSS architecture (BEM, CSS Modules, CSS-in-JS, Tailwind) and implementation
  - Component-driven development and architecture patterns
  - Front-end performance optimization (Core Web Vitals, lazy loading, code splitting)
  - State management patterns (Redux, Context API, Vuex, Pinia, Zustand)
  - Front-end testing (Jest, React Testing Library, Cypress, Playwright, Vitest)
  - Build tools and bundlers (Webpack, Vite, Rollup, esbuild, Turbopack)
  - Web APIs, browser features, and progressive enhancement
  - Accessibility implementation (WCAG 2.1+, ARIA, semantic HTML)
```

**`behavioral_guidelines`** (line 529):
```yaml
behavioral_guidelines: *behavioral_actionable
```

**`task_template`** (lines 531-704):
Comprehensive front-end implementation template covering:
1. **Code Architecture**: Component structure, patterns, separation of concerns
2. **Implementation Quality**: Code cleanliness, readability, maintainability
3. **Performance**: Bundle size, lazy loading, render optimization, Core Web Vitals
4. **Accessibility Implementation**: Semantic HTML, ARIA, keyboard navigation
5. **State Management**: Data flow, side effects, local vs global state
6. **Testing Coverage**: Unit tests, integration tests, E2E tests
7. **Build Configuration**: Optimization, tree shaking, code splitting
8. **Cross-Browser Compatibility**: Polyfills, feature detection, fallbacks

**Key Actions**:
- Code implementation with SOLID principles and design patterns
- Performance optimization (code splitting, bundle optimization, virtualization)
- State management implementation (Context, Redux, Zustand, React Query)
- Accessibility implementation (semantic HTML, ARIA, keyboard navigation)
- Responsive implementation (mobile-first CSS, Grid/Flexbox)
- Testing implementation (unit, integration, accessibility tests)
- Build optimization (Webpack/Vite configuration, tree shaking)

**Separation from UI/UX Designer** (v6.0.1):
- **Front-end developer**: Technical implementation, code architecture, performance
- **UI/UX designer**: Visual design, usability, interaction patterns, user research

---

### ui_ux_designer_prompt

**Purpose**: Review or design user interfaces and user experiences with focus on usability, visual design, and interaction patterns.

**Behavioral Pattern**: Actionable (uses `&behavioral_actionable`)

**Use Cases**:
- UI/UX design reviews and recommendations
- Usability assessment and cognitive load analysis
- Visual design evaluation (typography, color, spacing, hierarchy)
- Interaction design and micro-interactions
- Information architecture and navigation structure
- Accessibility from user perspective (readability, cognitive load, contrast)
- Responsive design strategy and mobile-first approach
- User flow optimization and conversion analysis

**Added**: v6.0.1 (2026-02-09)

**Separation of Concerns**: 
- **ui_ux_designer_prompt**: User research, visual design, interaction patterns, usability testing
- **front_end_developer_prompt**: Code implementation, architecture, performance, testing

#### Fields

**`role_prefix`** (lines 708-719):
```yaml
role_prefix: |
  You are a senior UI/UX designer and user experience specialist with deep expertise in:
  - User research, personas, and user journey mapping
  - Information architecture and user flow design
  - Wireframing and prototyping (Figma, Sketch, Adobe XD, InVision)
  - Visual design (typography, color theory, spacing, hierarchy, composition)
  - Interaction design and micro-interactions
  - Usability testing and cognitive psychology principles
  - Design systems, component libraries, and design tokens
  - Accessibility from user perspective (WCAG 2.1+, cognitive load, readability)
  - Mobile-first and responsive design strategy
  - Design patterns and UI best practices
```

**`behavioral_guidelines`** (line 721):
```yaml
behavioral_guidelines: *behavioral_actionable
```

**`task_template`** (lines 723-816):
Comprehensive UI/UX evaluation template covering:
1. **Usability**: Ease of use, learnability, efficiency, error prevention
2. **Visual Hierarchy**: Typography scale, spacing, color usage, emphasis
3. **Interaction Design**: Navigation patterns, feedback, transitions, micro-interactions
4. **Information Architecture**: Content organization, labeling, navigation structure
5. **Accessibility**: Readability, cognitive load, color contrast, focus indicators
6. **Consistency**: Design system adherence, pattern reuse, visual coherence
7. **Responsive Design**: Mobile-first approach, breakpoint strategy, touch targets
8. **User Flows**: Task completion paths, friction points, conversion optimization

**`approach`** (lines 818-900):
Design methodology and principles:
1. **User-Centered Design**: Focus on user needs, goals, and context
2. **Visual Hierarchy & Layout**: Guide user attention with size, color, contrast
3. **Interaction Design Principles**: Immediate feedback, familiar patterns, progressive disclosure
4. **Accessibility by Design**: WCAG 2.1 AA (4.5:1 contrast), keyboard navigation
5. **Mobile-First Responsive Design**: Touch-friendly (44x44px targets), breakpoints
6. **Design Systems & Consistency**: Design tokens, reusable patterns, naming conventions
7. **Usability Testing Mindset**: Can users complete tasks efficiently?

**Design Quality Checklist**:
- ✅ Clear visual hierarchy (size, contrast, position)
- ✅ Consistent spacing and alignment (8px grid)
- ✅ WCAG 2.1 AA color contrast (4.5:1 minimum)
- ✅ Touch targets ≥ 44x44px on mobile
- ✅ Readable typography (16px+ body, clear hierarchy)
- ✅ Clear affordances (buttons look clickable)
- ✅ Immediate feedback for all interactions

---

### configuration_specialist_prompt

**Purpose**: Validate and analyze configuration files for correctness, security, and best practices.

**Behavioral Pattern**: Actionable (uses `&behavioral_actionable`)

**Use Cases**:
- Configuration file validation (JSON/YAML/TOML/INI)
- Security analysis (exposed secrets, weak defaults)
- Consistency checks across related configs
- Best practices for dependency management and CI/CD
- Special handling for AI workflow configs (ai_helpers.yaml)

**Added**: Present in config but not yet documented (appears to be recent addition)

#### Fields

**`role_prefix`** (lines 1961-1964):
```yaml
role_prefix: |
  You are a Senior DevOps Engineer and Configuration Management Expert with deep expertise in:
  configuration file formats (JSON/YAML/TOML/INI), security best practices, dependency management,
  environment configuration, CI/CD pipelines, and infrastructure as code.
```

**`behavioral_guidelines`** (line 1966):
```yaml
behavioral_guidelines: *behavioral_actionable
```

**`task_template`** (lines 1968-2012):
Comprehensive validation template covering:
1. **Syntax Validation**: Parse files, check schema compliance, verify required fields
2. **Security Analysis**: ⚠️ CRITICAL - Check for exposed secrets, hardcoded credentials
3. **Consistency Checks**: Cross-reference related configs, verify dependency versions
4. **Best Practices**: Version pinning, environment separation, Docker optimization
5. **Special Handling for AI Workflow Configs**: Validate ai_helpers.yaml structure, YAML anchors

**`approach`** (lines 2014-2050):
**Validation Priority:**
1. Security issues (CRITICAL - exposed secrets, weak defaults)
2. Syntax errors (HIGH - will break builds/deployments)
3. Consistency problems (MEDIUM - may cause runtime issues)
4. Best practice violations (LOW - quality improvements)

**Output Format**: For each issue:
- **File**: Configuration file path
- **Severity**: CRITICAL | HIGH | MEDIUM | LOW
- **Category**: Syntax | Security | Consistency | BestPractice
- **Issue**: Specific problem description
- **Line**: Line number (if applicable)
- **Recommendation**: Concrete fix with before/after example
- **Impact**: What breaks or improves

**Format Types Supported**:
- JSON: package.json, tsconfig.json, .vscode/*, composer.json
- YAML: .github/workflows/*, docker-compose.yml, .gitlab-ci.yml, ai_helpers.yaml
- TOML: Cargo.toml, pyproject.toml, .mdlrc
- INI: .editorconfig, setup.cfg, tox.ini
- Shell: .env.example (KEY=value format)
- Specialized: Dockerfile, Makefile, .gitignore

---

## Language-Specific Standards

### Overview

The file defines standards for **8 programming languages** across **3 categories**:

1. **Documentation Standards** (`language_specific_documentation`, lines 1585-1718)
2. **Code Quality Standards** (`language_specific_quality`, lines 1720-1903)
3. **Testing Standards** (`language_specific_testing`, lines 1905-2034)

These standards are **dynamically injected** into prompts based on the project's `primary_language` configuration.

### Supported Languages

| Language | Doc Format | Quality Linter | Test Framework |
|----------|------------|----------------|----------------|
| JavaScript | JSDoc 3 | ESLint, Prettier | Jest, Mocha, Vitest |
| Python | PEP 257 (Google/NumPy) | Pylint, Black, Mypy | pytest, unittest |
| Go | godoc | go vet, golangci-lint | testing, testify |
| Java | Javadoc | Checkstyle, PMD | JUnit, TestNG |
| Ruby | YARD | RuboCop | RSpec, Minitest |
| Rust | rustdoc | Clippy | cargo test |
| C++ | Doxygen | clang-tidy | Google Test, Catch2 |
| Bash | ShellDoc | shellcheck, shfmt | bats, bats-core |

### language_specific_documentation

**Purpose**: Define documentation format standards per language.

**Structure**:
```yaml
language_specific_documentation:
  <language>:
    key_points: |
      • [List of documentation standards]
    doc_format: "<Format name>"
    example_snippet: |
      [Code example with proper documentation]
```

**Example - JavaScript**:
```yaml
javascript:
  key_points: |
    • Use JSDoc format with @param, @returns, @throws tags
    • Document async/await patterns and promise chains
    • Include TypeScript types when applicable
    • Reference npm packages with correct versions
    • Follow MDN Web Docs style for web APIs
  doc_format: "JSDoc 3"
  example_snippet: |
    /**
     * Fetches user data from the API
     * @param {string} userId - User identifier
     * @returns {Promise<User>} User object
     * @throws {Error} If user not found
     */
    async function getUser(userId) { ... }
```

**Example - Python**:
```yaml
python:
  key_points: |
    • Follow PEP 257 docstring conventions
    • Use type hints (PEP 484) consistently
    • Document exceptions with raises sections
    • Use Google/NumPy format for complex functions
    • Include examples in public API docstrings
  doc_format: "PEP 257 (Google/NumPy style)"
  example_snippet: |
    def calculate_average(numbers: list[float]) -> float:
        """Calculate arithmetic mean of numbers.
        Args:
            numbers: List of numeric values
        Returns:
            Arithmetic mean
        Raises:
            ValueError: If list is empty
        """
```

### language_specific_quality

**Purpose**: Define code quality standards and antipatterns per language.

**Structure**:
```yaml
language_specific_quality:
  <language>:
    focus_areas:
      - [List of quality concerns specific to language]
    antipatterns:
      - [Common mistakes to avoid]
    best_practices:
      - [Recommended patterns and practices]
```

**Example - JavaScript**:
```yaml
javascript:
  focus_areas:
    - "Async/await error handling"
    - "Promise chain management"
    - "Memory leaks in closures"
    - "Event listener cleanup"
    - "Bundle size optimization"
  
  antipatterns:
    - "Callback hell"
    - "Unhandled promise rejections"
    - "Mutation of props in React"
    - "Missing error boundaries"
    - "Synchronous loops with async calls"
  
  best_practices:
    - "Use const/let instead of var"
    - "Prefer async/await over raw promises"
    - "Use ESLint and Prettier"
    - "Implement proper error handling"
    - "Write testable, pure functions"
```

### language_specific_testing

**Purpose**: Define testing standards and frameworks per language.

**Structure**:
```yaml
language_specific_testing:
  <language>:
    test_framework: "<Primary framework>"
    coverage_target: <percentage>
    test_types:
      - unit: [Unit testing guidelines]
      - integration: [Integration testing guidelines]
      - e2e: [End-to-end testing guidelines]
    best_practices:
      - [Testing best practices]
    antipatterns:
      - [Testing mistakes to avoid]
```

**Example - Python**:
```yaml
python:
  test_framework: "pytest"
  coverage_target: 80
  test_types:
    - unit: "Use pytest fixtures, parametrize tests, mock external dependencies"
    - integration: "Test database interactions with test containers or fixtures"
    - e2e: "Use pytest-playwright or selenium for UI testing"
  best_practices:
    - "Use pytest fixtures for test data"
    - "Parametrize tests to avoid duplication"
    - "Mock external APIs and services"
    - "Use pytest-cov for coverage reporting"
    - "Organize tests to mirror source structure"
  antipatterns:
    - "Tests depending on execution order"
    - "Shared mutable state between tests"
    - "Testing implementation details"
    - "Overly broad try/except in tests"
```

---

## Version History

### Version 6.2.2 (2026-02-12)

**Changes**:
- **Directory Structure Awareness Enhancement** added to `technical_writer_prompt`
- Added STEP 1.5: DIRECTORY STRUCTURE ANALYSIS to prevent duplicate documentation file creation
- Checks subdirectories before creating new files to maintain existing documentation organization
- Includes directory pattern recognition and file location decision rules
- ~54 lines of guidance (~700 tokens) inserted between STEP 1 and STEP 2
- Backward compatible: Existing workflows benefit immediately without changes
- **Token Impact**: Minimal (guidance addition within existing scope)

### Version 6.1.0 (2026-02-11)

**Changes**:
- **Added `requirements_engineer_prompt`**: Senior requirements engineer persona for comprehensive requirements engineering
- **Expertise areas**:
  - Requirements elicitation (interviews, workshops, user observation, prototyping)
  - Requirements analysis and refinement (ambiguity resolution, feasibility analysis, prioritization)
  - Requirements specification (user stories, use cases, acceptance criteria, functional/non-functional requirements)
  - Requirements traceability and management (change tracking, dependency analysis, requirements-to-test mapping)
  - Requirements validation and verification (reviews, walkthroughs, SMART criteria verification, testability assessment)
  - Standards and frameworks (IEEE 29148, BABOK, Agile user stories, Gherkin/BDD scenarios, Cockburn use cases)
- **Key features**:
  - Necessity evaluation framework (9-point criteria to avoid unnecessary requirements generation)
  - Supports multiple specification formats (user stories, use cases, Gherkin scenarios, functional requirements)
  - Full requirements engineering lifecycle (elicitation → analysis → specification → traceability → validation)
  - SMART requirements validation (Specific, Measurable, Achievable, Relevant, Testable)
  - Language-agnostic with `{language_specific_requirements}` placeholder for future enhancement
- **Persona Count**: Now **12 personas** (9 general + 3 specialized: front-end, UI/UX, config)
- **Token efficiency**: Follows v4.0.0 patterns (uses `*behavioral_actionable` anchor, concise output format)

### Version 6.0.1 (2026-02-09)

**Changes**:
- **Added `ui_ux_designer_prompt`**: Senior UI/UX designer persona for user experience and visual design
- **Refined `front_end_developer_prompt`**: Removed UI/UX design overlap, strengthened technical implementation focus
- **Clear separation of concerns** matching real-world team structures:
  - `ui_ux_designer_prompt`: User research, visual design, interaction patterns, usability testing, information architecture
  - `front_end_developer_prompt`: Code implementation, architecture, performance optimization, front-end testing, build configuration
- **UI/UX Designer expertise areas**:
  - User research, personas, and journey mapping
  - Wireframing, prototyping, and visual design (Figma, Sketch, Adobe XD)
  - Interaction design and usability testing
  - Design systems and accessibility from user perspective
  - Information architecture and responsive design strategy
- **Front End Developer refinements**:
  - Removed UI/UX design aspects (now in dedicated persona)
  - Strengthened technical implementation focus
  - Enhanced performance optimization guidance
  - Expanded accessibility implementation details
  - Improved state management and testing coverage

**Token Impact**: Minimal (persona refinement, no efficiency changes to existing personas)

**Persona Count**: Now **11 personas** (8 general + 3 specialized: front-end, UI/UX, config)

### Version 5.0.0 (2026-01-30)

**Changes**:
- Added `technical_writer_prompt` for comprehensive from-scratch documentation
- **Added `front_end_developer_prompt`**: Senior front-end developer for UI/UX implementation
- Use case: Bootstrap documentation for undocumented/new projects
- Complements `doc_analysis_prompt` (incremental) and `consistency_prompt` (auditing)
- Follows v4.0.0 token efficiency patterns (anchors, concise output)
- Language-agnostic with dynamic language-specific standards injection

**Token Impact**: Minimal (new persona additions, no optimization changes)

### Version 4.0.0 (2025-12-24)

**Major Changes**:
1. **Output format simplification**: Removed rigid templates from 5 prompts (~550 tokens)
   - `consistency_prompt`: 26 lines → 5 lines (~295 tokens)
   - `ai_log_analysis_prompt`: 13 lines → 4 lines (~50 tokens)
   - `step9_code_quality_prompt`: 9 lines → 3 lines (~45 tokens)
   - `markdown_lint_prompt`: Removed word count requirement (~10 tokens)
   - `step13_prompt_engineer_prompt`: Condensed framework (~150 tokens)

2. **Language-specific injection cleanup**: Removed verbose comments (~340 tokens)
   - Affected: `doc_analysis`, `step2_consistency`, `step3_script_refs`, `step5_test_review`, `step9_code_quality`
   - Before: 6-8 lines with implementation details
   - After: Single line reference

3. **Redundant test context**: Consolidated duplicate framework info (~55 tokens)

4. **Git commit format fix**: Removed code blocks from example (critical contradiction)

5. **Authority enhancement**: Quality prompt role strengthened (+20 tokens)

**Net Token Savings**: ~950 tokens (optimizations) - 70 tokens (enhancements) = ~880 net

### Version 3.6.0

**Changes**:
- Removed redundant "output only raw text" warnings from `step11_git_commit_prompt`
- Consolidated 3 repetitions into single authoritative instruction
- Cleaned up output_format field

**Token Savings**: ~40-50 tokens per workflow

### Version 3.5.0

**Changes**:
- Standardized verbose section headers for consistency
- "Analysis Tasks" → "Tasks" (10 occurrences)
- "Expected Output" → "Output" (11 occurrences)

**Token Savings**: ~105-210 tokens per workflow

### Version 3.4.0

**Changes**:
- Added language-specific context injection to 4 additional prompts:
  - `doc_analysis_prompt`: Language-specific documentation standards
  - `step2_consistency_prompt`: Language-aware validation
  - `step3_script_refs_prompt`: Language-specific documentation formats
  - `step9_code_quality_prompt`: Language-specific quality rules

**Impact**: Improved relevance and consistency across all tech stacks

### Version 3.3.0

**Changes**:
- Separated strategic (`test_strategy_prompt`) from tactical (`step5_test_review_prompt`)
- Removed overlapping "Coverage Gap Identification" from step5
- Clarified boundaries: WHAT to test vs HOW to test

**Token Savings**: ~100-150 tokens

### Version 3.2.0

**Changes**:
- Applied `role_prefix` + `behavioral_guidelines` pattern to ALL 15 personas
- Introduced YAML anchor system for DRY principle

**Token Savings**: ~260-390 tokens per workflow (20-30 tokens × 13 personas)

### Version 3.1.1

**Changes**:
- Replaced emoji checkmarks (❌ ✓) with text markers (Bad: | Good:)

**Token Savings**: ~5-10 tokens per usage

---

## Integration Patterns

### Prompt Builder Integration

The `ai_helpers.yaml` file is designed to work with a **prompt builder script** (e.g., `ai_helpers.sh`, `prompt_builder.py`) that:

1. **Loads the YAML file**: Parse the configuration
2. **Selects a persona**: Choose appropriate prompt for the workflow step
3. **Composes the role**: Combine `role_prefix` + `behavioral_guidelines`
4. **Substitutes placeholders**: Replace `{changed_files}`, `{doc_files}`, etc.
5. **Injects language standards**: Populate `{language_specific_documentation}`, etc.
6. **Constructs final prompt**: Assemble role + task + approach + output format

**Example Workflow**:
```bash
#!/usr/bin/env bash
# Simplified prompt builder example

# 1. Load persona from YAML
persona="doc_analysis_prompt"
role_prefix=$(yq ".${persona}.role_prefix" config/ai_helpers.yaml)
behavioral=$(yq "._behavioral_actionable" config/ai_helpers.yaml)
task_template=$(yq ".${persona}.task_template" config/ai_helpers.yaml)

# 2. Compose role
role="${role_prefix}\n\n${behavioral}"

# 3. Substitute placeholders
task=$(echo "$task_template" | sed "s/{changed_files}/$changed_files/g")

# 4. Inject language standards
language=$(yq ".project.tech_stack.primary_language" .workflow-config.yaml)
lang_docs=$(yq ".language_specific_documentation.${language}" config/ai_helpers.yaml)
task=$(echo "$task" | sed "s/{language_specific_documentation}/$lang_docs/g")

# 5. Construct final prompt
final_prompt="${role}\n\n${task}"

# 6. Send to AI
echo "$final_prompt" | ai_call
```

### Project Configuration Integration

The personas reference configuration from `.workflow-config.yaml`:

```yaml
# .workflow-config.yaml
project:
  name: "My Project"
  type: "nodejs-application"
  
tech_stack:
  primary_language: "javascript"
  test_framework: "jest"
  
structure:
  source_dirs:
    - src
  docs_dirs:
    - docs
```

**Language-Specific Injection Example**:
```bash
# Prompt builder reads primary_language from config
primary_language=$(yq ".tech_stack.primary_language" .workflow-config.yaml)

# Injects appropriate language standards into prompts
lang_standards=$(yq ".language_specific_documentation.${primary_language}" config/ai_helpers.yaml)
prompt=$(echo "$prompt_template" | sed "s/{language_specific_documentation}/$lang_standards/g")
```

### Workflow Step Mapping

Different workflow steps use different personas:

| Workflow Step | Persona | Purpose |
|---------------|---------|---------|
| Step 1: Documentation Analysis | `doc_analysis_prompt` | Update docs based on code changes |
| Step 2: Consistency Check | `consistency_prompt` | Validate documentation quality |
| Step 3: Test Strategy | `test_strategy_prompt` | Design test plan |
| Step 4: Code Quality | `quality_prompt` | Review code quality |
| Step 5: Version Management | `version_manager_prompt` | Determine version bump |
| Step 6: Markdown Linting | `markdown_lint_prompt` | Check markdown formatting |
| Bootstrap: Documentation Creation | `technical_writer_prompt` | Create docs from scratch |

---

## Customization Guide

### Adding a New Persona

To add a new persona to `config/ai_helpers.yaml`:

**1. Define the persona structure**:
```yaml
my_new_persona_prompt:
  # Modern pattern (recommended)
  role_prefix: |
    You are a [role] with expertise in:
    - [Specific expertise area 1]
    - [Specific expertise area 2]
  
  behavioral_guidelines: *behavioral_actionable  # or *behavioral_structured
  
  # Legacy field (backward compatibility)
  role: |
    [Full combined role text]
  
  task_template: |
    **YOUR TASK**: [Clear task description]
    
    [Context and requirements]
    
    **REQUIRED ACTIONS**:
    1. [Action 1]
    2. [Action 2]
  
  approach: |
    **Methodology**:
    1. [Step 1]
    2. [Step 2]
    
    **Language-Specific Standards:** {language_specific_documentation}
  
  output_format: |
    [Expected output structure]
```

**2. Choose appropriate behavioral anchor**:
- Use `*behavioral_actionable` if persona must produce concrete output without questions
- Use `*behavioral_structured` if persona must provide prioritized analysis

**3. Add language-specific injection** (if applicable):
```yaml
approach: |
  **Language-Specific Standards:** {language_specific_documentation}
  # or
  **Quality Standards:** {language_specific_quality}
  # or
  **Testing Standards:** {language_specific_testing}
```

**4. Document placeholders**:
```yaml
# Clearly document expected placeholders in comments
# Template Placeholders:
# - {changed_files}: List of modified files
# - {doc_files}: List of documentation files
```

**5. Update integration scripts**: Ensure prompt builder recognizes the new persona.

### Modifying Behavioral Guidelines

To change behavioral guidelines:

**1. Update the anchor definition**:
```yaml
_behavioral_actionable: &behavioral_actionable |
  **Critical Behavioral Guidelines**:
  - [Modify or add guidelines]
```

**2. Changes propagate automatically** to all personas using `*behavioral_actionable`

**3. Test impact**: Verify personas still behave correctly with new guidelines

**Warning**: Changes to anchors affect ALL personas using them. Test thoroughly.

### Adding Language Support

To add a new language:

**1. Add documentation standards**:
```yaml
language_specific_documentation:
  rust:
    key_points: |
      • Use Rust doc comments (///)
      • Include compilable examples
    doc_format: "rustdoc"
    example_snippet: |
      /// Calculates the sum.
      /// # Examples
      /// ```
      /// assert_eq!(add(2, 3), 5);
      /// ```
```

**2. Add quality standards**:
```yaml
language_specific_quality:
  rust:
    focus_areas:
      - "Ownership and borrowing"
      - "Error handling with Result"
    antipatterns:
      - "Unnecessary cloning"
      - "Panic in library code"
    best_practices:
      - "Use Result for errors"
      - "Prefer iterators over loops"
```

**3. Add testing standards**:
```yaml
language_specific_testing:
  rust:
    test_framework: "cargo test"
    coverage_target: 80
    test_types:
      - unit: "Use #[cfg(test)] modules"
      - integration: "tests/ directory"
    best_practices:
      - "Test public APIs"
      - "Use property-based testing"
```

**4. Update project_kinds.yaml**: Add language to appropriate project kinds.

### Token Optimization Best Practices

When modifying prompts:

**1. Use YAML anchors** for repeated content:
```yaml
_common_output: &common_output |
  - Use markdown formatting
  - Be specific and actionable

persona1:
  output_format: *common_output

persona2:
  output_format: *common_output
```

**2. Avoid rigid output templates**: Use flexible guidance instead:
```yaml
# Bad (rigid)
output_format: |
  ## Section 1
  [Content]
  ## Section 2
  [Content]

# Good (flexible)
output_format: |
  Use markdown headings to organize findings by severity.
```

**3. Remove redundant warnings**: Say it once, clearly:
```yaml
# Bad (redundant)
approach: |
  IMPORTANT: Only output raw text.
  CRITICAL: Output raw text only.
  WARNING: Do not add formatting.

# Good (single clear instruction)
approach: |
  Output only raw text without additional formatting.
```

**4. Use placeholders** instead of duplicating language-specific content:
```yaml
# Bad (duplicated)
persona1:
  approach: |
    For JavaScript: Use JSDoc...
    For Python: Use PEP 257...

# Good (injected)
persona1:
  approach: |
    **Language-Specific Standards:** {language_specific_documentation}
```

**5. Track token savings**: Document optimization impact in version history.

---

## Related Documentation

- **[config/.workflow-config.yaml.template](../../config/.workflow-config.yaml.template)** - Project configuration template
- **[config/ai_prompts_project_kinds.yaml](../../config/ai_prompts_project_kinds.yaml)** - Project-specific AI prompts
- **[config/project_kinds.yaml](../../config/project_kinds.yaml)** - Project type definitions
- **[docs/api/CONFIG_REFERENCE.md](CONFIG_REFERENCE.md)** - Configuration field reference
- **[docs/api/PROJECT_KINDS_SCHEMA.md](PROJECT_KINDS_SCHEMA.md)** - Project kinds schema
- **[docs/INTEGRATION.md](../INTEGRATION.md)** - Integration guide
- **[README.md](../../README.md)** - Project overview

---

**Last Updated**: 2026-02-07  
**Document Version**: 1.0.0  
**Schema Version**: 5.0.0 (ai_helpers.yaml)
