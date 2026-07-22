# Express installation and CI test

DIGAMMA_EVAL_EXPRESS_INSTALL

The repository's CI workflow validates installation with:

```sh
npm install
```

After dependencies are installed, run the same CI test command with:

```sh
npm run test-ci
```

The CI test script runs the project test suite with coverage reporting enabled.
