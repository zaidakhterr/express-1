# Express install and CI test

DIGAMMA_EVAL_EXPRESS_INSTALL

From the repository root, install the project dependencies with:

```sh
npm install
```

Run the same test command used by the repository's CI workflow with:

```sh
npm run test-ci
```

The CI test command runs the npm test suite with coverage reporting. The full
test suite is intentionally left to the evaluation harness.
