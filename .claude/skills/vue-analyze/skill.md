---
name: vue-analyze
description: Analyze Vue 3 component structure and suggest optimizations for performance and code reuse
tags: [vue, frontend, performance, refactoring]
---

# Vue Component Analysis Skill

Analyze Vue 3 components for performance optimizations and code reuse opportunities.

## Analysis Areas

### 1. Performance Optimizations
- **Computed vs Methods**: Flag methods that should be computed properties
- **Reactivity Overhead**: Identify unnecessary reactive refs or deep watchers
- **Component Splitting**: Suggest breaking large components into smaller ones
- **Virtual Scrolling**: Recommend for large lists (>100 items)
- **Lazy Loading**: Identify components that could be lazy-loaded
- **Event Handler Optimization**: Check for inline arrow functions in templates
- **Template Compilation**: Look for v-if/v-show misuse

### 2. Code Reuse Opportunities
- **Composables**: Extract repeated logic into composables
- **Shared Components**: Identify duplicate UI patterns across components
- **Props Consolidation**: Find components with similar prop patterns
- **Utility Functions**: Extract repeated calculations/transformations
- **Slot Patterns**: Suggest using slots for flexibility

### 3. Composition API Best Practices
- **Ref vs Reactive**: Appropriate use of ref() vs reactive()
- **Computed Dependencies**: Ensure computed properties have proper dependencies
- **Watch Efficiency**: Check for unnecessary watchers or improper cleanup
- **Lifecycle Hooks**: Verify proper onMounted/onUnmounted usage
- **Template Refs**: Check for proper template ref usage

### 4. Reactivity Issues
- **Lost Reactivity**: Destructuring reactive objects without toRefs
- **Stale Closures**: Accessing reactive state in async callbacks
- **Deep Watchers**: Unnecessary deep: true in watchers
- **Array Mutations**: Direct array index assignments breaking reactivity

## Instructions

When invoked with a component path or multiple paths:

1. **Read the component(s)** using the Read tool
2. **Analyze each area** systematically
3. **Prioritize findings** by impact (high/medium/low)
4. **Provide specific recommendations** with code examples
5. **Estimate effort** for each optimization (minutes/hours)

## Output Format

```markdown
# Vue Component Analysis: [ComponentName]

## Executive Summary
- [X] performance issues found (Y high priority)
- [X] code reuse opportunities
- [X] reactivity concerns

## High Priority Issues

### 1. [Issue Title]
**Impact:** High | **Effort:** 15 mins | **Category:** Performance

**Current Code:**
```vue
[problematic code snippet]
```

**Recommendation:**
[specific improvement]

**Optimized Code:**
```vue
[improved code snippet]
```

**Benefits:**
- [specific benefit 1]
- [specific benefit 2]

---

## Medium Priority Issues
[same format]

## Code Reuse Opportunities
[same format]

## Summary & Next Steps
1. [Highest priority action]
2. [Second priority action]
3. [Third priority action]

Estimated total effort: [X] hours
Expected performance gain: [X]%
```

## Example Usage

```bash
# Analyze a single component
/vue-analyze client/src/views/Dashboard.vue

# Analyze multiple components
/vue-analyze client/src/views/*.vue

# Analyze with specific focus
/vue-analyze client/src/views/Orders.vue --focus=performance

# Compare components for reuse patterns
/vue-analyze client/src/views/Orders.vue client/src/views/Inventory.vue --find-common
```

## Analysis Checklist

- [ ] Read component file(s)
- [ ] Check for computed vs methods opportunities
- [ ] Identify reactive overhead
- [ ] Look for duplicate logic across files
- [ ] Check v-for key usage
- [ ] Review watch usage
- [ ] Examine component size/complexity
- [ ] Check for inline event handlers
- [ ] Review prop definitions and validation
- [ ] Identify composable extraction opportunities
- [ ] Check template optimization (v-if vs v-show)
- [ ] Review lifecycle hook usage
- [ ] Check for proper cleanup in onUnmounted

## Rules

1. **Always provide code examples** - Don't just describe, show the fix
2. **Prioritize by impact** - High-impact, low-effort wins come first
3. **Be specific** - Reference line numbers and exact code snippets
4. **Consider context** - A pattern might be fine in one place, problematic in another
5. **Estimate realistically** - Give honest effort estimates
6. **Focus on Vue 3** - Use Composition API patterns, not Options API
7. **Check existing patterns** - Align recommendations with project conventions

## Integration with Project

This skill works with the existing codebase patterns:
- Uses `client/src/api.js` for API calls
- Follows filter system in `client/src/composables/`
- Aligns with i18n structure in `client/src/locales/`
- Respects design system colors and styles

## Advanced Features

### Composable Extraction
When suggesting composables, provide:
- File path: `client/src/composables/use[Name].js`
- Full composable code
- Usage example in original component
- Benefits and trade-offs

### Component Splitting
When suggesting splits:
- Proposed component structure
- Props interface
- Event emissions
- Slot usage
- File organization

### Performance Metrics
Where possible, estimate:
- Render time improvement
- Bundle size reduction
- Memory usage impact
- Re-render frequency reduction
