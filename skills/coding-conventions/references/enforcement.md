# Enforcement

Let the compiler and the linter carry every rule they can; review carries the rest. Settings are for TypeScript with `typescript-eslint`; other languages have equivalents (strict null checking, exhaustive-match warnings, a ban list in the linter).

## Compiler options

```jsonc
{
  "compilerOptions": {
    "strict": true,                          // includes strictNullChecks
    "noUncheckedIndexedAccess": true,        // arr[i] and record[key] carry undefined, so they get narrowed
    "exactOptionalPropertyTypes": true,      // `x?: T` no longer accepts an explicit undefined
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noPropertyAccessFromIndexSignature": true,
    "useUnknownInCatchVariables": true       // part of strict; listed because the adapter pattern relies on it
  }
}
```

## Lint rules

| Rule | Enforces |
|---|---|
| `@typescript-eslint/strict-boolean-expressions` | No truthiness tests |
| `@typescript-eslint/prefer-nullish-coalescing` | Library `undefined` narrowed with `??`, not `\|\|` (which also swallows `0` and `''`) |
| `@typescript-eslint/no-non-null-assertion` | No `!` to dodge narrowing |
| `@typescript-eslint/switch-exhaustiveness-check` | Every reason and state handled |
| `@typescript-eslint/no-floating-promises`, `no-misused-promises` | No unawaited result or silent rejection |
| `@typescript-eslint/only-throw-error` | Throws are real errors |
| `@typescript-eslint/no-unused-vars` plus an unused-export tool | Export hygiene |
| `no-restricted-imports` (per-folder config) | Module import allow-lists |

### `no-restricted-syntax` selectors

Scope these to declared types in product code; exempt raw input schema files and the wire mapper.

```js
'no-restricted-syntax': ['error',
  { selector: 'TSNullKeyword', message: 'Name the absent state instead of null.' },
  { selector: 'TSUndefinedKeyword', message: 'Name the absent state instead of undefined.' },
  { selector: 'TSPropertySignature[optional=true]', message: 'Optional properties only on raw input shapes.' },
  { selector: 'ThrowStatement', message: 'Return a Result; throw only for bugs, startup abort or transport mapping.' },
  { selector: 'TryStatement > BlockStatement.block[body.length>1]', message: 'A try wraps one call into an external dependency and none of our code.' },
  { selector: 'ClassDeclaration[superClass.name="Error"]', message: 'No error classes for expected failures; use a closed reason union. The one Fault class lives in the assertion helper.' },
]
```

Allow `ThrowStatement` in the three permitted places through file-level overrides (the assertion helper, the composition root, transport adapters), not with inline disables scattered through the code. The assertion helper's override also allows its one `class Fault extends Error`; no other file may declare an error class. The single-statement `try` selector is a heuristic: `.block` limits it to the `try` body (without it, a multi-statement `finally` block matches too), a `const x = await call()` or `x = await call()` statement counts as one, and it cannot tell a call into an external dependency from a call into your own code, which review checks.

## Review-only

These need judgement; put them on the review checklist:

- Whether a failure is expected (value) or a bug (throw): the classification question.
- Whether the one call inside a `try` is a call into an external dependency, with none of your own code (parsing, mapping, logging, branching) beside it.
- Whether a reason union is closed, named for what the caller can do, and translated only where the vocabulary changes.
- Magic values in the range of a plain `number` or a branded string.
- `string | 'literal'` collapses: the compiler accepts it silently. A custom rule can flag a string-literal union member next to `string`.
- Whether a default behaves exactly like the caller sending it.
- Log content: identifiers and sizes only, no library messages. A secret-leak check in tests helps; see `golden-tests`.
- One deployable: whether a proposed split states a concrete reason.
- Honest names, one name per concept, parse separated from decide, lifecycle in one map.
