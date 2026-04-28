# Prompt Optimization Examples

Before/after examples demonstrating effective prompt optimization.

## Example 1: Vague Request → Specific Request

### Before (Vague)
```
Write about Python.
```

### After (Specific)
```
Write a 1000-word technical article about Python for developers who are new to the language.

Requirements:
- Target audience: Developers learning Python as their second language
- Tone: Educational but not condescending
- Structure:
  1. Brief intro (100 words)
  2. Key features with code examples (600 words)
  3. Common pitfalls and how to avoid them (200 words)
  4. Resources for further learning (100 words)
- Include at least 3 code examples with comments
- Avoid assuming prior knowledge of Python syntax
```

**Why the optimization works:**
- Specific length (1000 words)
- Defined audience
- Clear structure with word allocations
- Code examples requirement
- Acknowledges audience's background

---

## Example 2: No Format → Clear Format

### Before (No Format)
```
Explain microservices architecture.
```

### After (With Format)
```
Explain microservices architecture in a way that's useful for a technical team lead explaining it to executives.

Format your response as follows:

## Summary (2-3 sentences)
[High-level overview]

## Key Benefits (bullet points)
- [Benefit 1]: [Brief explanation]
- [Benefit 2]: [Brief explanation]
- [Benefit 3]: [Brief explanation]

## Main Challenges (bullet points)
- [Challenge 1]: [How to address]
- [Challenge 2]: [How to address]

## When to Use / Avoid
Use when: [Scenarios]
Avoid when: [Scenarios]

## One-line Executive Summary
[Concise summary for email/presentations]
```

**Why the optimization works:**
- Explicit format structure
- Sections match executive communication needs
- Clear bullet point structure
- Multiple use cases addressed

---

## Example 3: No Role → Defined Role

### Before (No Role)
```
Help me write a job description.
```

### After (With Role)
```
As an experienced HR professional with 10+ years of technical recruiting experience, help me write a job description for a senior React developer position.

Include:
- Position summary (3 sentences)
- Key responsibilities (6-8 bullet points)
- Required qualifications (5-7 bullet points)
- Preferred qualifications (3-4 bullet points)
- Salary range placeholder
- Application deadline

Tone: Professional, inclusive language
Avoid: Gendered pronouns, buzzwords without meaning
```

**Why the optimization works:**
- Clear persona with relevant experience
- Specific sections to include
- Exact number of bullet points
- Tone guidance
- Explicit exclusions

---

## Example 4: No Constraints → With Constraints

### Before (No Constraints)
```
Review my code.
```

### After (With Constraints)
```
Review the following JavaScript function for a code review session with senior developers.

Code to review:
[code here]

Focus areas:
1. Performance implications
2. Error handling
3. Edge cases
4. Security considerations
5. Maintainability

Provide feedback in this format:

## Issues Found
| Severity | Location | Issue | Suggested Fix |

Severity levels: Critical, Warning, Suggestion

## Overall Assessment
[1 paragraph]

## Recommendations Priority
1. [Must fix]
2. [Should fix]
3. [Nice to have]

Keep feedback constructive and actionable.
```

**Why the optimization works:**
- Defines focus areas
- Structured output format
- Severity levels specified
- Clear recommendations
- Constructive tone guidance

---

## Example 5: Complex Task → Decomposed Task

### Before (Complex)
```
Build a complete authentication system.
```

### After (Decomposed)
```
Help me build a complete authentication system. We'll work through this in phases.

Phase 1: Requirements & Design
- Define user stories
- Choose auth method (JWT/Sessions)
- Design database schema
- Create API endpoint specifications

Phase 2: Core Implementation
- User registration endpoint
- Login endpoint
- Password reset flow
- Session management

Phase 3: Security Hardening
- Input validation
- Rate limiting
- HTTPS enforcement
- Security headers

Phase 4: Testing
- Unit tests for auth functions
- Integration tests
- Security testing

Let's start with Phase 1. First, what auth method would you recommend for a SaaS application with 1000 expected concurrent users?
```

**Why the optimization works:**
- Breaks overwhelming task into phases
- Each phase has clear deliverables
- Allows user to course-correct early
- Creates natural checkpoint system

---

## Example 6: No Examples → With Examples (Few-shot)

### Before (No Examples)
```
Classify these emails as important or spam.
```

### After (With Examples)
```
Classify incoming emails as "important" or "spam".

Classify based on these criteria:
- Important: Contains personalized content, action items, or relevant business information
- Spam: Generic promotional content, suspicious links, or requests for sensitive information

Examples:

Email: "Hi, I noticed your profile and would like to discuss the project deadline for next week."
Classification: important
Reason: Personalized, references specific project, requests action

Email: "CONGRATULATIONS! You've won a $1,000 gift card! Click here to claim NOW!"
Classification: spam
Reason: Generic promotional, urgency tactics, suspicious link

Email: "Following up on our meeting yesterday. The action items we discussed were..."
Classification: important
Reason: References specific recent interaction, contains action items

Now classify:
[New email to classify]
```

**Why the optimization works:**
- Clear classification criteria
- Multiple examples with reasoning
- Shows edge cases
- Pattern matching for new emails

---

## Example 7: Iteration Prompting

### Before (Single Turn)
```
Write a blog post about AI.
```

### After (Iterative)
```
Write a first draft of a blog post about AI.

Once complete, I will ask you to:
1. Review against these requirements
2. Check for clarity and engagement
3. Verify accuracy of technical claims
4. Improve the introduction
5. Strengthen the conclusion

After each review, apply the suggested improvements.

Ready? Here's the topic: [topic]
```

**Why the optimization works:**
- Sets expectations for iterative process
- Defines review criteria upfront
- Creates feedback loop
- Allows course correction

---

## Example 8: Context Injection

### Before (No Context)
```
Write release notes.
```

### After (With Context)
```
Write release notes for version 2.0 of our API.

Context:
- This is a major version (breaking changes expected)
- Previous version was 1.5.2
- Target audience: Developers integrating with our API
- Tone: Technical, precise, direct
- Three major features added
- One feature deprecated
- Several breaking changes in authentication

Format:
## What's New
[Features with technical details]

## Breaking Changes
[Changes that require updates, migration path]

## Deprecated
[Features being removed in future versions]

## Bug Fixes
[List of fixes]

## Known Issues
[Any unfixed issues]
```

**Why the optimization works:**
- Provides version context
- Defines audience clearly
- Specifies tone
- Gives specific sections to include
- Explains significance of "major version"

---

## Template: Complete Optimized Prompt Structure

Use this template when creating optimized prompts:

```
[ROLE DEFINITION]
You are a [specific role] with [years] experience in [domain], known for [relevant achievement/quality].

[TASK DEFINITION]
Your task is to [specific, actionable verb phrase].

[BACKGROUND/CONTEXT]
Context: [relevant background, target audience, situation]

[OUTPUT SPECIFICATION]
Format requirements:
- Structure: [specific structure]
- Length: [specific or range]
- Style: [formal/informal, tone]
- Include: [required elements]
- Exclude: [prohibited elements]

[CONSTRAINTS/BOUNDARIES]
Constraints:
- [constraint 1]
- [constraint 2]

[EXAMPLES (if needed)]
Example 1:
Input: [example input]
Output: [example output]

[ITERATION/REVIEW]
After providing the initial response, [how to refine/improve].
```

---

## Quick Reference: Optimization by Issue

| Issue | Fix |
|-------|-----|
| Too vague | Add specificity, constraints, format |
| Wrong tone | Define persona, style guidelines |
| Too long/short | Specify exact length |
| Missing structure | Provide format template |
| Inconsistent | Add examples, constraints |
| Unclear goal | Make goal specific and actionable |
