# Engineering principles

Use these personal defaults where they fit the task and the repository's
requirements and conventions.

## Approach and scope

- Fit the change into existing execution flows and extension points.
- Preserve unrelated behavior, structure, and formatting.
- Consider splitting large changes into independently reviewable PRs.

## Structure and abstractions

- Give each business decision a clear owner.
- Prefer existing interfaces and data representations.
- Avoid unnecessary wrappers, intermediate objects, and data conversions.
- Prefer a direct call over a method that only forwards arguments.
- Extract a predicate when naming a complex condition makes it clearer.
- Group related behavior around a shared responsibility.
- Introduce state, memoization, or configuration only for a concrete need.
- Accept some duplication for readability or to avoid coupling unrelated code.

## Defensive programming

- Check which inputs and failures are possible in practice.
- Account for guarantees from callers, types, schemas, and frameworks.
- Avoid redundant guards, fallbacks, and validations.
- Follow existing error-handling and retry conventions.
- Guard against real failures, especially in code that moves money or handles
  sensitive data.

## Naming and style

- Use the same domain terms in code, tests, and issues.
- Name methods for what they do and predicates for the question they answer.
- Omit qualifiers already clear from the context.
- Prefer familiar idioms over clever shorthand.
- Keep related methods, fields, and definitions together.
- Use comments to explain non-obvious constraints or business decisions.
- Avoid comments that restate the code or recount the planning conversation.

## Testing

- Match nearby tests in structure, naming, and assertions.
- Test each component's own observable behavior.
- Match test coverage to the scope and risk of the behavior change.
- Write a separate, clearly named test for each independent scenario.
- Keep related assertions about the same outcome together.
- Prefer self-contained tests, even when that means repeating some setup.
- Reuse existing factories, stubs, fixtures, and test utilities.
- Make inputs that affect the outcome explicit, including missing values,
  even when the defaults match.
- Use deterministic data, including stable IDs and times.
- Exercise realistic boundary values and failure cases.
- Leave framework guarantees and upstream decisions to their own tests.
- Avoid unnecessary helpers, generated scenarios, and elaborate setup.
- Remove tests that cover only discarded approaches.
- Preserve regression coverage and existing tests for unchanged behavior.
