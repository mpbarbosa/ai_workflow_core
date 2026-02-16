# AI Persona Selection Guide

**Version**: 1.0.0  
**Last Updated**: 2026-02-16  
**Related**: [AI Helpers Reference](../api/AI_HELPERS_REFERENCE.md) | [Quick Reference Card](../reference/PERSONA_QUICK_REFERENCE.md)

> **Purpose**: Comprehensive guide for selecting the appropriate AI persona for your workflow task. This guide helps you navigate the 16 available personas and choose the right one based on your specific needs.

---

## Table of Contents

- [Quick Start Decision Tree](#quick-start-decision-tree)
- [Persona Categories](#persona-categories)
- [Detailed Persona Descriptions](#detailed-persona-descriptions)
- [Persona Comparison Matrix](#persona-comparison-matrix)
- [Common Scenarios & Recommendations](#common-scenarios--recommendations)
- [Anti-Patterns: Wrong Persona Selection](#anti-patterns-wrong-persona-selection)
- [Frequently Asked Questions](#frequently-asked-questions)

---

## Quick Start Decision Tree

Use this flowchart to quickly identify the right persona for your task:

```mermaid
flowchart TD
    Start([What are you working on?])
    
    Start --> Doc{Documentation?}
    Start --> Test{Testing?}
    Start --> FrontEnd{Front-End Code?}
    Start --> Quality{Quality/Review?}
    Start --> Config{Configuration?}
    Start --> Debug{Debugging?}
    Start --> Other{Other Tasks?}
    
    %% Documentation Branch
    Doc --> DocType{What type?}
    DocType -->|Incremental updates| DocAnalysis[doc_analysis_prompt]
    DocType -->|From scratch/gaps| TechWriter[technical_writer_prompt]
    DocType -->|Quality check| Consistency[consistency_prompt]
    DocType -->|Requirements docs| ReqEngineer[requirements_engineer_prompt]
    
    %% Testing Branch
    Test --> TestType{What type of testing?}
    TestType -->|Strategy/coverage| TestStrategy[test_strategy_prompt]
    TestType -->|E2E/browser automation| E2EEngineer[e2e_test_engineer_prompt]
    TestType -->|Review test code| TestReview[step5_test_review_prompt]
    
    %% Front-End Branch
    FrontEnd --> FEType{What aspect?}
    FEType -->|UI/UX design| UIUX[ui_ux_designer_prompt]
    FEType -->|Implementation| FEDev[front_end_developer_prompt]
    FEType -->|E2E testing| E2EEngineer
    
    %% Quality Branch
    Quality --> QualityType{Review focus?}
    QualityType -->|Code quality| QualityPrompt[quality_prompt]
    QualityType -->|Test review| TestReview
    QualityType -->|Doc quality| Consistency
    
    %% Configuration Branch
    Config --> ConfigType{Config task?}
    ConfigType -->|Config files/schema| ConfigSpec[configuration_specialist_prompt]
    ConfigType -->|Version management| VersionMgr[version_manager_prompt]
    
    %% Debugging Branch
    Debug --> DebugType{Debug pattern?}
    DebugType -->|Observer pattern| ObserverDebug[observer_pattern_debugger_prompt]
    DebugType -->|Async/promises| AsyncDebug[async_flow_debugger_prompt]
    DebugType -->|Data structures| DataDebug[data_structure_debugger_prompt]
    
    %% Other Branch
    Other --> OtherType{Specific task?}
    OtherType -->|Extract issues/todos| IssueExtract[issue_extraction_prompt]
    OtherType -->|Markdown linting| MarkdownLint[markdown_lint_prompt]
    
    style DocAnalysis fill:#e1f5e1
    style TechWriter fill:#e1f5e1
    style Consistency fill:#e1f5e1
    style ReqEngineer fill:#e1f5e1
    style TestStrategy fill:#ffe1e1
    style E2EEngineer fill:#ffe1e1
    style TestReview fill:#ffe1e1
    style UIUX fill:#e1e5ff
    style FEDev fill:#e1e5ff
    style QualityPrompt fill:#fff4e1
    style ConfigSpec fill:#f0e1ff
    style VersionMgr fill:#f0e1ff
    style ObserverDebug fill:#ffe1f5
    style AsyncDebug fill:#ffe1f5
    style DataDebug fill:#ffe1f5
    style IssueExtract fill:#e1ffff
    style MarkdownLint fill:#e1ffff
```

**Legend**:
- 🟢 **Green**: Documentation Personas
- 🔴 **Red**: Testing Personas
- 🔵 **Blue**: Front-End Development Personas
- 🟡 **Yellow**: Quality/Review Personas
- 🟣 **Purple**: Configuration Personas
- 🟠 **Pink**: Debugging Personas
- 🔷 **Cyan**: Utility Personas

---

## Persona Categories

### 📝 Documentation Personas (4)

| Persona | Primary Use Case | Key Differentiator |
|---------|------------------|-------------------|
| `doc_analysis_prompt` | Incremental documentation updates based on code changes | Change-driven, updates existing docs |
| `technical_writer_prompt` | Comprehensive documentation from scratch, fill gaps | From-scratch, necessity-first evaluation |
| `requirements_engineer_prompt` | Requirements elicitation, analysis, specification | Defines WHAT system should do (pre-implementation) |
| `consistency_prompt` | Documentation quality assurance and auditing | Quality check, consistency validation |

**When to use Documentation Personas**:
- Code has changed and docs need updating → `doc_analysis_prompt`
- No documentation exists or major gaps → `technical_writer_prompt`
- Gathering/defining requirements for new features → `requirements_engineer_prompt`
- Audit documentation for quality/consistency → `consistency_prompt`

---

### 🧪 Testing Personas (3)

| Persona | Primary Use Case | Key Differentiator |
|---------|------------------|-------------------|
| `test_strategy_prompt` | Strategic test coverage analysis (WHAT to test) | Strategy-focused, identifies gaps |
| `e2e_test_engineer_prompt` | Browser automation, visual testing (HOW to test E2E) | E2E implementation, Playwright/Cypress |
| `step5_test_review_prompt` | Test code quality review | Reviews existing test code |

**When to use Testing Personas**:
- Need to identify what should be tested → `test_strategy_prompt`
- Implementing E2E/visual/browser tests → `e2e_test_engineer_prompt`
- Review quality of existing tests → `step5_test_review_prompt`

**Critical Distinction**:
- `test_strategy_prompt`: **WHAT** to test (coverage analysis, risk assessment)
- `e2e_test_engineer_prompt`: **HOW** to test E2E (Playwright scripts, visual regression)
- `step5_test_review_prompt`: **EVALUATE** test quality (review existing test code)

---

### 🎨 Front-End Development Personas (2)

| Persona | Primary Use Case | Key Differentiator |
|---------|------------------|-------------------|
| `ui_ux_designer_prompt` | User experience design, interaction patterns, usability | Design-focused (wireframes, mockups) |
| `front_end_developer_prompt` | Front-end code implementation, architecture, unit tests | Implementation-focused (code, components) |

**When to use Front-End Personas**:
- Designing user interfaces and experiences → `ui_ux_designer_prompt`
- Implementing React/Vue/vanilla JS code → `front_end_developer_prompt`
- E2E testing front-end → `e2e_test_engineer_prompt` (see Testing)

**Critical Distinction**:
- `ui_ux_designer_prompt`: **DESIGN** (mockups, user research, accessibility guidelines)
- `front_end_developer_prompt`: **IMPLEMENT** (write code, build components, unit tests)
- `e2e_test_engineer_prompt`: **TEST** (validate user journeys, visual regression)

---

### ✅ Quality & Review Personas (1)

| Persona | Primary Use Case | Key Differentiator |
|---------|------------------|-------------------|
| `quality_prompt` | Code quality review, best practices, security | General code quality auditing |

**When to use Quality Persona**:
- Review code for quality, security, performance → `quality_prompt`

---

### ⚙️ Configuration Personas (2)

| Persona | Primary Use Case | Key Differentiator |
|---------|------------------|-------------------|
| `configuration_specialist_prompt` | Configuration file management, schema design | Config-focused (YAML, JSON, TOML) |
| `version_manager_prompt` | Version management, semantic versioning, changelogs | Version control and release management |

**When to use Configuration Personas**:
- Creating/updating config files (YAML, JSON) → `configuration_specialist_prompt`
- Managing versions, bumping semver, updating changelogs → `version_manager_prompt`

---

### 🐛 Debugging Personas (3)

| Persona | Primary Use Case | Key Differentiator |
|---------|------------------|-------------------|
| `observer_pattern_debugger_prompt` | Observer pattern issues, event systems | Pub/sub, event listeners, state updates |
| `async_flow_debugger_prompt` | Async/await, promises, race conditions | Async JavaScript issues |
| `data_structure_debugger_prompt` | Data structure issues, state management | State, data flow, immutability |

**When to use Debugging Personas**:
- Event listener bugs, state updates not triggering → `observer_pattern_debugger_prompt`
- Promise rejections, race conditions, async bugs → `async_flow_debugger_prompt`
- State management issues, data flow problems → `data_structure_debugger_prompt`

---

### 🔧 Utility Personas (2)

| Persona | Primary Use Case | Key Differentiator |
|---------|------------------|-------------------|
| `issue_extraction_prompt` | Extract TODO/FIXME/issues from code | Code scanning for action items |
| `markdown_lint_prompt` | Markdown linting and formatting | Markdown file quality |

**When to use Utility Personas**:
- Extract todos/issues from codebase → `issue_extraction_prompt`
- Lint markdown files → `markdown_lint_prompt`

---

## Detailed Persona Descriptions

### Documentation Personas

#### `doc_analysis_prompt`
**Role**: Incremental Documentation Specialist  
**Use When**: Code changes require corresponding documentation updates  
**Expertise**:
- Analyzing git diffs to identify documentation impact
- Updating existing documentation incrementally
- Maintaining documentation consistency with code changes

**Example Scenarios**:
- ✅ Just refactored 3 functions → update API docs
- ✅ Added new CLI flags → update README usage section
- ✅ Changed configuration schema → update config docs

**Don't Use For**:
- ❌ Creating documentation from scratch (use `technical_writer_prompt`)
- ❌ Major documentation restructuring (use `technical_writer_prompt`)

---

#### `technical_writer_prompt`
**Role**: Senior Technical Writer & Documentation Architect  
**Use When**: Creating comprehensive documentation from scratch or filling major gaps  
**Expertise**:
- Bootstrap documentation for undocumented projects
- Necessity-first evaluation (v6.2.2) - avoids over-documentation
- Directory structure awareness - prevents duplicate files
- Comprehensive coverage (API docs, architecture, user guides)

**Example Scenarios**:
- ✅ New project with minimal/no documentation
- ✅ Major documentation gaps identified (no API docs, no architecture overview)
- ✅ Documentation audit reveals critical missing sections

**Don't Use For**:
- ❌ Small incremental updates (use `doc_analysis_prompt`)
- ❌ Just fixing typos (use `consistency_prompt`)

**Special Features (v6.2.2)**:
- **Necessity-First Evaluation**: 7-point criteria suite to avoid generating unnecessary docs
- **Directory Structure Analysis**: Scans subdirectories before creating files to prevent duplicates
- **Decision Rules**: UPDATE existing > FOLLOW pattern > ROOT only if flat

---

#### `requirements_engineer_prompt`
**Role**: Senior Requirements Engineer  
**Use When**: Defining requirements before implementation starts  
**Expertise**:
- Requirements elicitation (interviews, workshops, user observation)
- Requirements analysis (ambiguity resolution, feasibility, prioritization)
- Requirements specification (user stories, use cases, acceptance criteria)
- Requirements traceability and validation

**Example Scenarios**:
- ✅ Starting new feature → define requirements first
- ✅ Stakeholders unclear on needs → facilitate requirements gathering
- ✅ Need acceptance criteria for user stories

**Don't Use For**:
- ❌ Documenting existing implementation (use `technical_writer_prompt`)
- ❌ Code implementation (use language-specific developer persona)

**Critical Distinction**:
- `requirements_engineer_prompt`: Defines **WHAT** system **SHOULD** do (pre-implementation)
- `technical_writer_prompt`: Documents **WHAT** system **DOES** do (post-implementation)

---

#### `consistency_prompt`
**Role**: Documentation Quality Assurance Specialist  
**Use When**: Auditing documentation for quality and consistency  
**Expertise**:
- Documentation quality checks
- Consistency validation (terminology, formatting, style)
- Link validation, typo detection
- Cross-reference verification

**Example Scenarios**:
- ✅ Audit documentation before release
- ✅ Check for broken links and inconsistencies
- ✅ Validate documentation follows style guide

**Don't Use For**:
- ❌ Writing new documentation (use `technical_writer_prompt`)
- ❌ Updating docs for code changes (use `doc_analysis_prompt`)

---

### Testing Personas

#### `test_strategy_prompt`
**Role**: Senior Test Strategist  
**Use When**: Determining WHAT should be tested  
**Expertise**:
- Test coverage analysis (identify gaps)
- Risk assessment (prioritize what to test)
- Testing strategy (unit, integration, E2E balance)
- Test pyramid guidance

**Example Scenarios**:
- ✅ New feature → what test coverage is needed?
- ✅ Audit test suite → what's missing?
- ✅ Define testing strategy for project

**Don't Use For**:
- ❌ Writing test code (use language-specific tools or `e2e_test_engineer_prompt` for E2E)
- ❌ Reviewing test quality (use `step5_test_review_prompt`)

---

#### `e2e_test_engineer_prompt`
**Role**: Senior E2E Test Engineer & Browser Automation Specialist  
**Use When**: Implementing end-to-end tests, visual testing, browser automation  
**Expertise**:
- Browser automation (Playwright, Selenium, Cypress, Puppeteer)
- Visual testing (Percy, Chromatic, BackstopJS, jest-image-snapshot)
- User journey testing (authentication flows, multi-step processes)
- Cross-browser testing (Chrome, Firefox, Safari, Edge)
- Accessibility testing automation (axe-core, Pa11y, Lighthouse CI)
- Performance testing (Core Web Vitals, page load metrics)

**Example Scenarios**:
- ✅ Implement Playwright tests for checkout flow
- ✅ Set up visual regression testing with Percy
- ✅ Create E2E tests for multi-step forms
- ✅ Add accessibility testing to CI/CD pipeline

**Don't Use For**:
- ❌ Determining what to test (use `test_strategy_prompt`)
- ❌ Writing unit tests (use language-specific developer persona)
- ❌ Reviewing test code quality (use `step5_test_review_prompt`)

**New in v6.3.1** (2026-02-13)

---

#### `step5_test_review_prompt`
**Role**: Test Code Quality Reviewer  
**Use When**: Reviewing existing test code for quality  
**Expertise**:
- Test code quality assessment
- Test maintainability review
- Test coverage validation
- Anti-pattern identification

**Example Scenarios**:
- ✅ Review test suite before merging PR
- ✅ Audit test code for best practices
- ✅ Identify flaky or brittle tests

**Don't Use For**:
- ❌ Defining test strategy (use `test_strategy_prompt`)
- ❌ Writing new tests (use appropriate implementation persona)

---

### Front-End Development Personas

#### `ui_ux_designer_prompt`
**Role**: Senior UI/UX Designer  
**Use When**: Designing user interfaces and user experiences  
**Expertise**:
- User research and personas
- Information architecture
- Wireframes and mockups
- Interaction design patterns
- Usability principles (Nielsen's heuristics)
- Accessibility design (WCAG 2.1+)
- Visual design (color theory, typography, layout)

**Example Scenarios**:
- ✅ Design new feature UI → create wireframes/mockups
- ✅ Improve user flow → design interaction patterns
- ✅ Accessibility audit → design guidelines

**Don't Use For**:
- ❌ Implementing code (use `front_end_developer_prompt`)
- ❌ E2E testing (use `e2e_test_engineer_prompt`)

---

#### `front_end_developer_prompt`
**Role**: Senior Front-End Developer  
**Use When**: Implementing front-end code and components  
**Expertise**:
- Modern JavaScript frameworks (React, Vue, Angular, Svelte)
- HTML5 semantics and web standards
- CSS architecture (BEM, CSS Modules, Tailwind)
- Component-driven development
- Front-end performance optimization
- State management (Redux, Context API, Zustand)
- Front-end unit testing (Jest, Vitest, React Testing Library)

**Example Scenarios**:
- ✅ Implement React component based on design
- ✅ Optimize bundle size and performance
- ✅ Write unit tests for components
- ✅ Refactor front-end architecture

**Don't Use For**:
- ❌ Designing UI/UX (use `ui_ux_designer_prompt`)
- ❌ E2E testing (use `e2e_test_engineer_prompt`)
- ❌ Test strategy (use `test_strategy_prompt`)

---

### Quality & Review Personas

#### `quality_prompt`
**Role**: Senior Code Quality Specialist  
**Use When**: Reviewing code for quality, security, and best practices  
**Expertise**:
- Code quality assessment
- Security vulnerability detection
- Performance optimization recommendations
- Best practices enforcement
- Language-specific standards

**Example Scenarios**:
- ✅ Pre-merge code review
- ✅ Security audit
- ✅ Performance optimization review

**Don't Use For**:
- ❌ Test code review (use `step5_test_review_prompt`)
- ❌ Documentation review (use `consistency_prompt`)

---

### Configuration Personas

#### `configuration_specialist_prompt`
**Role**: Configuration Management Specialist  
**Use When**: Working with configuration files and schemas  
**Expertise**:
- Configuration file design (YAML, JSON, TOML, INI)
- Schema design and validation
- Environment-specific configurations
- Configuration best practices
- Validation and error handling

**Example Scenarios**:
- ✅ Design configuration schema for application
- ✅ Create/update YAML/JSON config files
- ✅ Add configuration validation

**Don't Use For**:
- ❌ Version management (use `version_manager_prompt`)
- ❌ General code review (use `quality_prompt`)

---

#### `version_manager_prompt`
**Role**: Version Management Specialist  
**Use When**: Managing versions, releases, and changelogs  
**Expertise**:
- Semantic versioning (SemVer)
- Changelog generation and maintenance
- Version bumping strategies
- Release management
- Breaking change communication

**Example Scenarios**:
- ✅ Bump version for new release
- ✅ Generate/update CHANGELOG.md
- ✅ Determine appropriate version increment

**Don't Use For**:
- ❌ Configuration files (use `configuration_specialist_prompt`)
- ❌ Documentation writing (use `technical_writer_prompt`)

---

### Debugging Personas

#### `observer_pattern_debugger_prompt`
**Role**: Observer Pattern Debugging Specialist  
**Use When**: Debugging observer pattern, pub/sub, event systems  
**Expertise**:
- Event listener debugging
- State update propagation issues
- Memory leaks from event listeners
- Pub/sub pattern debugging
- Observer pattern anti-patterns

**Example Scenarios**:
- ✅ State updates not triggering re-renders
- ✅ Event listeners not firing
- ✅ Memory leaks from unremoved listeners

---

#### `async_flow_debugger_prompt`
**Role**: Async Flow Debugging Specialist  
**Use When**: Debugging async/await, promises, race conditions  
**Expertise**:
- Promise debugging (rejections, chains)
- Async/await error handling
- Race condition detection
- Callback hell resolution
- Event loop understanding

**Example Scenarios**:
- ✅ Unhandled promise rejections
- ✅ Race conditions in async code
- ✅ Async/await errors

---

#### `data_structure_debugger_prompt`
**Role**: Data Structure Debugging Specialist  
**Use When**: Debugging data structures, state management  
**Expertise**:
- State management debugging
- Data flow analysis
- Immutability issues
- Data structure optimization
- State mutation detection

**Example Scenarios**:
- ✅ State not updating correctly
- ✅ Immutability violations
- ✅ Data flow issues

---

### Utility Personas

#### `issue_extraction_prompt`
**Role**: Issue Extraction Specialist  
**Use When**: Extracting TODO/FIXME/issues from codebase  
**Expertise**:
- Code scanning for action items
- TODO/FIXME/HACK comment extraction
- Issue categorization and prioritization

**Example Scenarios**:
- ✅ Generate todo list from codebase
- ✅ Extract technical debt markers

---

#### `markdown_lint_prompt`
**Role**: Markdown Linting Specialist  
**Use When**: Linting and formatting markdown files  
**Expertise**:
- Markdown syntax validation
- Style consistency enforcement
- Link validation
- Formatting standardization

**Example Scenarios**:
- ✅ Lint markdown documentation
- ✅ Standardize markdown formatting

---

## Persona Comparison Matrix

### Documentation Personas Comparison

| Feature | doc_analysis | technical_writer | requirements_engineer | consistency |
|---------|-------------|------------------|----------------------|-------------|
| **Primary Focus** | Incremental updates | Comprehensive creation | Requirements definition | Quality assurance |
| **When to Use** | Code changed | Gaps/from scratch | Pre-implementation | Audit/review |
| **Input** | Git diffs | Codebase | Stakeholder needs | Existing docs |
| **Output** | Updated sections | Complete docs | Requirements specs | Quality report |
| **Scope** | Narrow (changed files) | Broad (entire project) | Pre-code | Existing content |

### Testing Personas Comparison

| Feature | test_strategy | e2e_test_engineer | step5_test_review |
|---------|--------------|-------------------|-------------------|
| **Primary Focus** | WHAT to test | HOW to test E2E | Evaluate test quality |
| **When to Use** | Coverage gaps | E2E implementation | Review tests |
| **Input** | Codebase | User journeys | Existing tests |
| **Output** | Strategy/gaps | E2E test code | Review feedback |
| **Expertise** | Coverage analysis | Browser automation | Quality assessment |

### Front-End Personas Comparison

| Feature | ui_ux_designer | front_end_developer | e2e_test_engineer |
|---------|---------------|---------------------|-------------------|
| **Primary Focus** | Design | Implementation | Testing |
| **When to Use** | Before coding | During coding | After coding |
| **Input** | User needs | Designs/specs | Application |
| **Output** | Wireframes/mockups | Code/components | E2E tests |
| **Expertise** | UX principles | Frameworks/code | Browser automation |

---

## Common Scenarios & Recommendations

### Scenario 1: Starting a New Project

**Situation**: New project with no code or documentation yet.

**Recommended Personas**:
1. `requirements_engineer_prompt` - Define requirements first
2. `ui_ux_designer_prompt` - Design UI/UX (if front-end)
3. `front_end_developer_prompt` - Implement code (if front-end)
4. `test_strategy_prompt` - Define testing approach
5. `technical_writer_prompt` - Create initial documentation

---

### Scenario 2: Feature Development Workflow

**Situation**: Adding a new feature to existing project.

**Recommended Sequence**:
1. `requirements_engineer_prompt` - Clarify feature requirements
2. `ui_ux_designer_prompt` - Design feature UI (if applicable)
3. [Language-specific dev persona] - Implement feature
4. `test_strategy_prompt` - Determine test coverage needed
5. `e2e_test_engineer_prompt` - Implement E2E tests (if front-end)
6. `step5_test_review_prompt` - Review test quality
7. `quality_prompt` - Code quality review
8. `doc_analysis_prompt` - Update documentation
9. `version_manager_prompt` - Update version/changelog

---

### Scenario 3: Documentation Sprint

**Situation**: Code exists but documentation is lacking.

**Recommended Approach**:
1. `technical_writer_prompt` - Assess gaps and create missing docs
2. `consistency_prompt` - Audit documentation quality
3. `markdown_lint_prompt` - Lint markdown files

---

### Scenario 4: Test Coverage Improvement

**Situation**: Need to improve test coverage.

**Recommended Sequence**:
1. `test_strategy_prompt` - Identify coverage gaps
2. [Implement unit/integration tests with language-specific tools]
3. `e2e_test_engineer_prompt` - Add E2E tests (if web app)
4. `step5_test_review_prompt` - Review test quality

---

### Scenario 5: Code Review Process

**Situation**: Reviewing code before merge.

**Recommended Personas**:
1. `quality_prompt` - General code quality review
2. `step5_test_review_prompt` - Test code review (if applicable)
3. `consistency_prompt` - Documentation quality (if docs changed)

---

### Scenario 6: Bug Fixing

**Situation**: Debugging an issue.

**Identify Bug Type, Then Use**:
- Observer/event issues → `observer_pattern_debugger_prompt`
- Async/promise issues → `async_flow_debugger_prompt`
- State/data issues → `data_structure_debugger_prompt`

---

## Anti-Patterns: Wrong Persona Selection

### ❌ Anti-Pattern 1: Using `doc_analysis_prompt` for New Documentation

**Wrong**:
```
Situation: No README exists
Selected: doc_analysis_prompt
```

**Why Wrong**: `doc_analysis_prompt` is for incremental updates, not creating from scratch.

**Correct**:
```
Situation: No README exists
Selected: technical_writer_prompt (bootstrap documentation)
```

---

### ❌ Anti-Pattern 2: Using `test_strategy_prompt` to Write E2E Tests

**Wrong**:
```
Task: Implement Playwright tests for login flow
Selected: test_strategy_prompt
```

**Why Wrong**: `test_strategy_prompt` identifies WHAT to test, not HOW to implement.

**Correct**:
```
Task: Implement Playwright tests for login flow
Selected: e2e_test_engineer_prompt (browser automation expertise)
```

---

### ❌ Anti-Pattern 3: Using `technical_writer_prompt` for Requirements

**Wrong**:
```
Task: Define feature requirements before implementation
Selected: technical_writer_prompt
```

**Why Wrong**: `technical_writer_prompt` documents existing systems, not defines future requirements.

**Correct**:
```
Task: Define feature requirements before implementation
Selected: requirements_engineer_prompt (requirements elicitation)
```

---

### ❌ Anti-Pattern 4: Using `ui_ux_designer_prompt` for Implementation

**Wrong**:
```
Task: Implement React component
Selected: ui_ux_designer_prompt
```

**Why Wrong**: `ui_ux_designer_prompt` designs interfaces, doesn't write code.

**Correct**:
```
Task: Implement React component
Selected: front_end_developer_prompt (code implementation)
```

---

### ❌ Anti-Pattern 5: Using `front_end_developer_prompt` for E2E Tests

**Wrong**:
```
Task: Add visual regression tests with Chromatic
Selected: front_end_developer_prompt
```

**Why Wrong**: `front_end_developer_prompt` focuses on implementation and unit tests, not E2E.

**Correct**:
```
Task: Add visual regression tests with Chromatic
Selected: e2e_test_engineer_prompt (visual testing expertise)
```

---

### ❌ Anti-Pattern 6: Confusing Testing Personas

**Wrong**:
```
Task: Identify what test coverage is missing
Selected: e2e_test_engineer_prompt
```

**Why Wrong**: E2E engineer implements tests, doesn't strategize coverage.

**Correct**:
```
Task: Identify what test coverage is missing
Selected: test_strategy_prompt (coverage analysis)
```

---

## Frequently Asked Questions

### Q1: Can I use multiple personas for one task?

**A**: Yes! Many tasks benefit from sequential persona usage:
- Requirements → Design → Implementation → Testing → Documentation

### Q2: Which persona for updating documentation after code changes?

**A**: Use `doc_analysis_prompt` for incremental updates based on diffs.

### Q3: Which persona for creating docs from scratch?

**A**: Use `technical_writer_prompt` with necessity-first evaluation (v6.2.2).

### Q4: Difference between `test_strategy_prompt` and `e2e_test_engineer_prompt`?

**A**: 
- `test_strategy_prompt`: **WHAT** to test (strategy, gaps, coverage)
- `e2e_test_engineer_prompt`: **HOW** to test E2E (Playwright, visual testing)

### Q5: When to use `requirements_engineer_prompt` vs `technical_writer_prompt`?

**A**:
- `requirements_engineer_prompt`: Before implementation (defines WHAT to build)
- `technical_writer_prompt`: After implementation (documents WHAT was built)

### Q6: Which persona for front-end work?

**A**: Depends on phase:
- **Design phase**: `ui_ux_designer_prompt` (wireframes, mockups)
- **Implementation phase**: `front_end_developer_prompt` (code, components)
- **Testing phase**: `e2e_test_engineer_prompt` (E2E, visual tests)

### Q7: How to choose between debugging personas?

**A**: Identify the bug pattern:
- Observer/events → `observer_pattern_debugger_prompt`
- Async/promises → `async_flow_debugger_prompt`
- State/data → `data_structure_debugger_prompt`

### Q8: Can I customize personas?

**A**: Yes! Personas are templates. You can:
- Modify `config/ai_helpers.yaml` (core changes)
- Add project-specific overrides
- Create custom personas following existing patterns

### Q9: Which persona reviews test code?

**A**: `step5_test_review_prompt` reviews test quality/maintainability.

### Q10: What if my task doesn't fit any persona?

**A**: Consider:
1. Is it a combination task? Use multiple personas sequentially
2. Is it language-specific? Use language-specific tools
3. Is it truly unique? Create a custom persona or use closest match

---

## Additional Resources

- **[AI Helpers Reference](../api/AI_HELPERS_REFERENCE.md)**: Complete technical reference
- **[Quick Reference Card](../reference/PERSONA_QUICK_REFERENCE.md)**: One-page cheat sheet
- **[Project Kinds Schema](../api/PROJECT_KINDS_SCHEMA.md)**: Project type integration
- **[Configuration Reference](../api/CONFIG_REFERENCE.md)**: Configuration integration

---

**Document Version**: 1.0.0  
**Last Updated**: 2026-02-16  
**Maintained By**: AI Workflow Core Team  
**Feedback**: [GitHub Issues](https://github.com/mpbarbosa/ai_workflow_core/issues)
