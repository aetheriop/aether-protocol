# Contributing

Changes to computation or money handling must include tests.

1. Set up the environment described in the [README](README.md#local-verification).
2. Run `python -m pytest -q` and `node --test tests/simulator.test.js` before opening a pull request.
3. Keep amounts in integer cents and tariffs in integer microdollars. Do not use floating-point arithmetic in settlement code.
4. Describe the economic scenario a change affects and why the expected values in the tests are correct.
