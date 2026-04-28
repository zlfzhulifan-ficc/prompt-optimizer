# Prompt Optimization Techniques

A comprehensive reference guide for optimizing prompts effectively.

## Core Techniques

### 1. Role Definition (角色定义)

Assign a specific persona to the AI to influence response style and expertise.

**Basic Format:**
```
You are a [profession] with [years] years of experience in [domain].
```

**Examples:**
- "You are a senior software architect with 15 years of experience in distributed systems."
- "You are a professional technical writer specializing in API documentation."
- "You are a data scientist who has worked at top tech companies."

**Why It Works:**
- Sets appropriate complexity level
- Influences vocabulary and tone
- Provides implicit knowledge boundaries
- Creates accountability in responses

### 2. Task Decomposition (任务分解)

Break complex tasks into smaller, manageable steps.

**When to Use:**
- Task has multiple distinct phases
- User's request is very broad
- Output requires structured approach

**Example:**
```
Before: "Help me build an app"
After: "Help me build an app following these steps:
1. Define requirements (we'll do this first)
2. Design database schema
3. Create API endpoints
4. Build frontend
Let's start with step 1."
```

### 3. Output Format Specification (输出格式指定)

Clearly define the structure and format of the response.

**Common Formats:**
- Markdown with headers
- Bullet points
- Numbered lists
- Tables
- JSON
- Code blocks with language
- Two-column layouts

**Example:**
```
Format the response as:
# Title
## Section 1
Content...
## Section 2
Content...
```

### 4. Context Injection (上下文注入)

Provide relevant background information to improve response accuracy.

**Types of Context:**
- Industry/domain background
- Target audience description
- Technical environment details
- Historical information
- Constraints and limitations

**Example:**
```
Context: This email is for enterprise clients in the fintech industry who prefer formal communication.
```

### 5. Constraint Setting (约束条件)

Define boundaries and rules the AI must follow.

**Common Constraints:**
- Word count / length limits
- Tone (formal/informal)
- prohibited content
- Audience restrictions
- Style requirements

**Example:**
```
Constraints:
- Maximum 200 words
- Use active voice
- Avoid jargon
- No emojis
- Include at least one data point
```

### 6. Example Provisioning (Few-shot Learning)

Provide examples of expected input-output pairs.

**When to Use:**
- Output format is complex
- Specific style required
- Edge cases to handle
- Domain-specific patterns

**Example:**
```
Example interaction:
Input: "What is React?"
Output: "React is a JavaScript library for building user interfaces, particularly single-page applications. Key features include:
- Component-based architecture
- Virtual DOM
- Unidirectional data flow
Learn more at: https://react.dev"
```

### 7. Chain of Thought (思维链)

Prompt the AI to explain its reasoning step by step.

**Technique:**
```
Before giving the answer, think through this step by step.
Show your reasoning process.
```

**Benefits:**
- Reduces errors
- Makes logic transparent
- Helps identify misconceptions
- Improves complex reasoning

### 8. Iteration Prompting

Guide the AI to refine and improve its own output.

**Pattern:**
```
Provide a first draft, then ask for:
1. Review against requirements
2. Identify gaps
3. Suggest improvements
4. Apply revisions
```

## Advanced Techniques

### 9. Negative Prompting

Specify what NOT to do, in addition to what to do.

**Example:**
```
Do:
- Use clear headers
- Include code examples
- Cite sources

Don't:
- Use technical jargon without explanation
- Skip error handling
- Include filler content
```

### 10. Conditional Branching

Specify different outputs based on conditions.

**Example:**
```
If the user provides code: Review it for bugs and suggest improvements
If the user asks a conceptual question: Explain with real-world analogies
If the user requests a list: Provide at least 5 items with descriptions
```

### 11. Meta-Prompting

Prompt the AI to think about how to approach the task.

**Example:**
```
Before answering, consider:
1. What is the user's likely experience level?
2. What additional context might be helpful?
3. What could go wrong with a naive answer?
4. How can I verify my response is accurate?
```

### 12. Persona Stacking

Combine multiple personas for specific expertise.

**Example:**
```
You are a technical writer who also has:
- Deep expertise in machine learning
- Experience teaching beginners
- Knowledge of documentation best practices
```

## Optimization Checklist

Use this checklist when optimizing prompts:

- [ ] Clear, specific goal statement
- [ ] Defined role/persona
- [ ] Specified output format
- [ ] Sufficient context provided
- [ ] Constraints clearly stated
- [ ] Length is appropriate
- [ ] Examples included if needed
- [ ] Instructions are unambiguous
- [ ] No conflicting requirements
- [ ] Actionable first step clear

## Common Issues and Fixes

### Issue: Response Too Vague
**Fix:** Add specificity, constraints, and format requirements

### Issue: Missing Context
**Fix:** Inject relevant background information

### Issue: Wrong Tone/Style
**Fix:** Define persona and tone explicitly

### Issue: Output Too Long/Short
**Fix:** Specify exact length constraints

### Issue: Missing Structure
**Fix:** Provide clear format template

### Issue: Inconsistent Results
**Fix:** Add examples and constraints

### Issue: AI Making Assumptions
**Fix:** State assumptions explicitly, ask clarifying questions

## Technique Application Priority

When optimizing, apply techniques in this order:

1. **Essential (Always Apply)**
   - Clear goal
   - Output format

2. **Highly Recommended**
   - Role definition
   - Context injection
   - Constraints

3. **When Needed**
   - Examples (few-shot)
   - Task decomposition
   - Chain of thought

## Token Efficiency Tips

- Put important instructions early
- Use concise language
- Avoid redundant phrases
- Combine similar constraints
- Use formatting efficiently
