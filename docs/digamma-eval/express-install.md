# Express installation and CI testing

DIGAMMA_EVAL_EXPRESS_INSTALL

From the repository root, install the project dependencies with the command used by the CI test job:

```sh
npm install
```

Run the CI-oriented test command with:

```sh
npm run test-ci
```

These commands are validated against the repository's `package.json` scripts and `.github/workflows/ci.yml` configuration.
