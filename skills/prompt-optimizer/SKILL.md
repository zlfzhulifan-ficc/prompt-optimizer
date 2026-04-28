---
name: prompt-optimizer
description: This skill should be used when the user asks to "optimize prompt", "improve prompt", "enhance prompt", "fix prompt", "refine prompt", "make prompt better", "optimize my prompt", "improve my prompt", "fix my prompt", or discusses prompt optimization, prompt engineering, prompt improvement, prompt enhancement. Also triggers when user wants to convert a vague prompt into an effective one.
version: 1.0.0
---

# Prompt Optimizer Skill

This skill provides comprehensive guidance for optimizing prompts to get better results from AI assistants.

## Purpose

Transform vague, incomplete, or ineffective prompts into clear, well-structured prompts that produce consistent, high-quality outputs.

## When This Skill Applies

This skill activates when optimizing, improving, or refining prompts. Common triggers:
- User provides a prompt and asks for optimization
- User describes a task and wants a better prompt
- User is unhappy with AI response quality
- User asks how to write a better prompt

## Optimization Framework

### Step 1: Analyze Original Prompt

Identify these common issues:
- **Vague goals**: Unclear about desired outcome
- **Missing context**: Insufficient background information
- **No role definition**: AI doesn't know who to act as
- **Undefined output**: Format not specified
- **Missing constraints**: Boundaries not stated
- **Too broad**: Task too large, needs decomposition

### Step 2: Apply Optimization Techniques

**A. Add Clear Role Definition**
Assign a specific persona to the AI:
```
You are an experienced [role] with [years] of experience in [domain].
```

**B. Specify Concrete Output Format**
State exactly what format the response should take:
- Markdown structure
- Bullet points or numbered lists
- JSON/TABLE format
- Word count limits
- Section headers

**C. Provide Context and Constraints**
Include relevant background:
- Target audience
- Tone and style
- Length requirements
- Industry/domain specifics
- Any known constraints

**D. Add Examples (Few-shot)**
Show examples of expected input-output pairs when output format is complex.

**E. Break Down Complex Tasks**
Decompose large tasks into smaller, manageable steps.

### Step 3: Generate Optimized Prompt

Combine all elements into a clear, well-structured prompt following this template:

```
[Role Definition]
You are a [specific role] with [expertise details].

[Task Definition]
Your task is to [specific action].

[Context and Background]
Background info: [relevant context]

[Output Requirements]
Format requirements:
- [specific format]
- [structure details]
- [length guidelines]

[Constraints]
Important constraints:
- [constraint 1]
- [constraint 2]

[Examples (if needed)]
Example:
Input: [example input]
Output: [example output]
```

## Quick Optimization Checklist

Before presenting the optimized prompt, verify:

- [ ] Goal is clear and specific
- [ ] Role/persona is defined
- [ ] Output format is specified
- [ ] Context is sufficient
- [ ] Constraints are stated
- [ ] Length is reasonable
- [ ] Examples provided if needed

## Output Format

When optimizing, provide:

1. **Analysis**: Briefly explain the issues found in original prompt
2. **Optimized Prompt**: The improved prompt with clear structure
3. **Explanation**: Key changes made and why

## Additional Resources

### Reference Files

For detailed optimization techniques:
- **`references/techniques.md`** - Comprehensive list of optimization techniques
- **`references/examples.md`** - Before/after optimization examples

### Technique Summary

1. **Role Assignment** - Give AI a specific persona
2. **Task Decomposition** - Break complex tasks into steps
3. **Output Specification** - Define exact format needed
4. **Context Injection** - Provide relevant background
5. **Constraint Setting** - State boundaries and rules
6. **Example Provisioning** - Show expected input/output

## Common Optimization Patterns

### Pattern 1: Vague → Specific
```
Before: "Write about AI"
After: "Write a 500-word technical article about AI impact on software development, targeting junior developers, in a neutral tone."
```

### Pattern 2: No Format → Clear Format
```
Before: "Explain React hooks"
After: "Explain React hooks using the following format:
1. Definition (1 sentence)
2. Common Use Cases (3 bullet points)
3. Code Example (with comments)"
```

### Pattern 3: No Role → Defined Role
```
Before: "Help me write code"
After: "As a senior full-stack developer with 10 years of experience, help me write production-ready React component code."
```
