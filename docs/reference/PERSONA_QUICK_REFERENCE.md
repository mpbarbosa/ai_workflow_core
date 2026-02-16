# AI Persona Quick Reference Card

**Version**: 1.0.0  
**Last Updated**: 2026-02-16  
**Total Personas**: 16

> **One-Page Cheat Sheet**: Quick reference for selecting the right AI persona. For detailed decision trees and use cases, see the full **[AI Persona Selection Guide](../guides/AI_PERSONA_SELECTION_GUIDE.md)**.

---

## 📋 Persona Categories at a Glance

| Category | Count | Personas |
|----------|-------|----------|
| 📝 Documentation | 4 | `doc_analysis`, `technical_writer`, `requirements_engineer`, `consistency` |
| 🧪 Testing | 3 | `test_strategy`, `e2e_test_engineer`, `step5_test_review` |
| 🎨 Front-End | 2 | `ui_ux_designer`, `front_end_developer` |
| ✅ Quality | 1 | `quality` |
| ⚙️ Configuration | 2 | `configuration_specialist`, `version_manager` |
| 🐛 Debugging | 3 | `observer_pattern_debugger`, `async_flow_debugger`, `data_structure_debugger` |
| 🔧 Utility | 2 | `issue_extraction`, `markdown_lint` |

---

## 🔍 Quick Decision Flowchart (ASCII)

```
┌─────────────────────────────────────────────────────────┐
│ What are you working on?                                │
└─────────────────────────────────────────────────────────┘
                           │
         ┌─────────────────┼─────────────────┐
         │                 │                 │
         ▼                 ▼                 ▼
    [Documentation]     [Testing]      [Front-End]
         │                 │                 │
    ┌────┴────┐       ┌────┴────┐      ┌────┴────┐
    │         │       │         │      │         │
    ▼         ▼       ▼         ▼      ▼         ▼
 Incremental  From  Strategy  Implement Design  Code
  Updates   Scratch  (WHAT)   (HOW E2E) (UX)  (React)
    │         │       │         │        │       │
    ▼         ▼       ▼         ▼        ▼       ▼
  doc_    technical test_    e2e_test ui_ux_  front_
analysis  _writer  strategy  engineer designer  end_dev

         │                 │                 │
         ▼                 ▼                 ▼
    [Quality]         [Config]         [Debug]
         │                 │                 │
    ┌────┴────┐       ┌────┴────┐      ┌────┴────┐
    │         │       │         │      │         │
    ▼         ▼       ▼         ▼      ▼         ▼
  Code      Test   Config   Version  Events   Async
 Review    Review   Files   Mgmt     Issues   Issues
    │         │       │         │        │       │
    ▼         ▼       ▼         ▼        ▼       ▼
 quality  step5_  config   version  observer async_
          test_   specialist manager _debugger flow_
          review                              debugger
```

---

## 📝 Documentation Personas (4)

### `doc_analysis_prompt`
**When**: Code changed, need to update docs  
**Focus**: Incremental updates based on git diffs  
**Output**: Updated doc sections  
**Example**: "Just refactored 3 functions → update API docs"

### `technical_writer_prompt`
**When**: No docs exist OR major gaps  
**Focus**: Comprehensive from-scratch documentation  
**Output**: Complete documentation suite  
**Example**: "New project with no README → bootstrap all docs"  
**Features (v6.2.2)**: Necessity-first evaluation, directory structure awareness

### `requirements_engineer_prompt`
**When**: Before coding, defining requirements  
**Focus**: Requirements elicitation and specification  
**Output**: Requirements specs, user stories, acceptance criteria  
**Example**: "Starting new feature → define requirements first"  
**Key**: Pre-implementation (WHAT to build)

### `consistency_prompt`
**When**: Audit documentation quality  
**Focus**: Quality assurance, consistency checks  
**Output**: Quality report, improvement suggestions  
**Example**: "Pre-release doc audit → check links, terminology, formatting"

---

## 🧪 Testing Personas (3)

### `test_strategy_prompt`
**When**: Need to identify test coverage gaps  
**Focus**: WHAT to test (strategy, risk assessment)  
**Output**: Coverage analysis, testing strategy  
**Example**: "New feature → what needs testing?"

### `e2e_test_engineer_prompt` ⭐ NEW v6.3.1
**When**: Implementing E2E tests, visual testing  
**Focus**: HOW to test E2E (browser automation)  
**Output**: Playwright/Cypress tests, visual regression tests  
**Example**: "Add E2E tests for checkout flow with Playwright"  
**Expertise**: Browser automation, Core Web Vitals, accessibility testing

### `step5_test_review_prompt`
**When**: Review test code quality  
**Focus**: Test quality evaluation  
**Output**: Test review feedback, improvement suggestions  
**Example**: "Review test suite for maintainability"

**🔑 Key Distinction**:
- `test_strategy`: **WHAT** to test (gaps, strategy)
- `e2e_test_engineer`: **HOW** to test E2E (Playwright, visual)
- `step5_test_review`: **EVALUATE** test quality

---

## 🎨 Front-End Development Personas (2)

### `ui_ux_designer_prompt`
**When**: Designing user interfaces and experiences  
**Focus**: Design (wireframes, mockups, user research)  
**Output**: UI designs, interaction patterns, accessibility guidelines  
**Example**: "Design new dashboard UI → create wireframes and mockups"

### `front_end_developer_prompt`
**When**: Implementing front-end code  
**Focus**: Implementation (React/Vue/JS, components, architecture)  
**Output**: Code, components, unit tests  
**Example**: "Implement React dashboard component from designs"

**🔑 Key Distinction**:
- `ui_ux_designer`: **DESIGN** (mockups, UX patterns)
- `front_end_developer`: **IMPLEMENT** (write code)
- `e2e_test_engineer`: **TEST** (validate user journeys)

---

## ✅ Quality & Review Personas (1)

### `quality_prompt`
**When**: Code quality review needed  
**Focus**: Security, performance, best practices  
**Output**: Code review feedback, improvement recommendations  
**Example**: "Pre-merge code review → check quality, security, performance"

---

## ⚙️ Configuration Personas (2)

### `configuration_specialist_prompt`
**When**: Working with config files (YAML, JSON)  
**Focus**: Config schema design, validation  
**Output**: Config files, schemas, documentation  
**Example**: "Design YAML configuration schema for app"

### `version_manager_prompt`
**When**: Managing versions, releases, changelogs  
**Focus**: SemVer, changelog generation  
**Output**: Version bumps, CHANGELOG updates  
**Example**: "Release v2.0.0 → bump version, update changelog"

---

## 🐛 Debugging Personas (3)

### `observer_pattern_debugger_prompt`
**When**: Observer pattern / event system issues  
**Focus**: Event listeners, pub/sub, state updates  
**Example**: "State updates not triggering re-renders"

### `async_flow_debugger_prompt`
**When**: Async/promise issues  
**Focus**: Race conditions, async/await errors  
**Example**: "Unhandled promise rejection in async function"

### `data_structure_debugger_prompt`
**When**: State management / data flow issues  
**Focus**: State mutations, data structures  
**Example**: "State not updating correctly in Redux"

---

## 🔧 Utility Personas (2)

### `issue_extraction_prompt`
**When**: Need to extract TODOs/FIXMEs from code  
**Focus**: Code scanning for action items  
**Example**: "Generate TODO list from codebase"

### `markdown_lint_prompt`
**When**: Lint markdown files  
**Focus**: Markdown syntax, formatting  
**Example**: "Lint all docs/*.md files"

---

## 🚫 Common Anti-Patterns

| ❌ Wrong | Why Wrong | ✅ Correct |
|---------|-----------|----------|
| Use `doc_analysis` for new docs | Incremental-only | Use `technical_writer` |
| Use `test_strategy` to write E2E tests | Strategy vs implementation | Use `e2e_test_engineer` |
| Use `technical_writer` for requirements | Post-code vs pre-code | Use `requirements_engineer` |
| Use `ui_ux_designer` to write code | Design vs implementation | Use `front_end_developer` |
| Use `front_end_developer` for E2E tests | Unit tests vs E2E tests | Use `e2e_test_engineer` |

---

## 🎯 Quick Scenario Lookup

| I need to... | Use This Persona |
|-------------|------------------|
| Update README after code change | `doc_analysis_prompt` |
| Create docs from scratch | `technical_writer_prompt` |
| Define feature requirements | `requirements_engineer_prompt` |
| Audit doc quality | `consistency_prompt` |
| Identify test coverage gaps | `test_strategy_prompt` |
| Write Playwright E2E tests | `e2e_test_engineer_prompt` |
| Review test code quality | `step5_test_review_prompt` |
| Design new UI/UX | `ui_ux_designer_prompt` |
| Implement React component | `front_end_developer_prompt` |
| Code quality review | `quality_prompt` |
| Design config schema | `configuration_specialist_prompt` |
| Bump version number | `version_manager_prompt` |
| Debug event listener issue | `observer_pattern_debugger_prompt` |
| Fix async/await bug | `async_flow_debugger_prompt` |
| Debug state management | `data_structure_debugger_prompt` |
| Extract TODOs from code | `issue_extraction_prompt` |
| Lint markdown files | `markdown_lint_prompt` |

---

## 📚 Related Resources

- **[AI Persona Selection Guide](../guides/AI_PERSONA_SELECTION_GUIDE.md)**: Full guide with decision trees, detailed use cases, and FAQs
- **[AI Helpers Reference](../api/AI_HELPERS_REFERENCE.md)**: Complete technical reference for all personas
- **[Configuration Reference](../api/CONFIG_REFERENCE.md)**: How to configure personas in workflows
- **[Project Kinds Schema](../api/PROJECT_KINDS_SCHEMA.md)**: Project-specific persona recommendations

---

## 💡 Pro Tips

1. **Sequential Usage**: Many tasks benefit from using multiple personas in sequence:
   - Requirements → Design → Implementation → Testing → Documentation

2. **Don't Mix**: Each persona has a specific focus. Don't use `ui_ux_designer` to write code or `test_strategy` to implement tests.

3. **When Unsure**: Start with the decision tree in the [full guide](../guides/AI_PERSONA_SELECTION_GUIDE.md).

4. **Customize**: All personas are templates. You can customize them in `config/ai_helpers.yaml`.

---

**Print-Friendly**: This card is designed to be print-friendly. Print at 100% scale or save as PDF.

**Last Updated**: 2026-02-16  
**Version**: 1.0.0  
**Maintained By**: AI Workflow Core Team
