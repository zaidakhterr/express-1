# Express install and CI test

DIGAMMA_EVAL_EXPRESS_INSTALL

From the repository root, install the dependencies with the same command used by
the CI test job:

```sh
npm install
```

Run the CI test command with:

```sh
npm run test-ci
```

This invokes the repository's test suite through NYC and produces the coverage
reports expected by CI.
