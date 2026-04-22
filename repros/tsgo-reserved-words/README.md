# `tsgo` reserved-words repro

This reproduces a `tsgo` crash against public Test262 sources.

## Setup

```sh
cd repros/tsgo-reserved-words
npm install
```

## Repro

```sh
npx tsgo --build --singleThreaded tsconfig.json
```

## Expected result

`tsgo` panics during declaration emit with a nil pointer dereference. The stack goes through `transformExpandoAssignment`.

The included source set is the upstream Test262 directory:

- `test/language/reserved-words/**/*`

The crash narrows to the file below during reduction work, though this repro keeps the directory-level include because that is the clean public repro verified in this clone:

- `test/language/reserved-words/unreserved-words.js`
