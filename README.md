# Aether Protocol

[![CI](https://github.com/aetheriop/aether-protocol/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aetheriop/aether-protocol/actions/workflows/ci.yml)

Public reference implementation of the Aether AI model gateway, agent task accounting, and pool settlement rules. The repository contains a runnable gateway prototype, independently verifiable settlement logic, and the shared calculator code used by the website. Actual participation terms and participant payouts are governed by the conditions of the specific position.

## Task lifecycle

```text
queued → production → QA → invoiced → settled
             │           │               │
             │           │      reconciliation of collected payment
             │           └── acceptance of the delivered result
             └── model gateway → token and cost accounting

Collected payment − expenses − reserves → distribution base
Distribution base → participant margin share
Active capital × separate rate → turnover reward
```

| Section | What you can verify |
| --- | --- |
| [gateway](gateway/) | Non-streaming `POST /v1/chat/completions` endpoint, key revocation, token journal, and computed request charges. |
| [settlement](settlement/) | Settlement window sizing, reserve caps, tranche waterfall, and halved turnover rate after unlock. |
| [ledger](ledger/) | SQLite schema for budgets, charges, collected payments, and package status transitions. |
| [policies](policies/policy.json) | Example spending limits and waterfall configuration. |
| [simulator](simulator/index.js) | Pool window and batch economics calculators shared with the website. |
| [tests](tests/) | Settlement math, budget spending, metering, key revocation, and both calculators. |

### How a settlement window is computed

A collected payment of 1,000 USD minus 420 USD for models and infrastructure, 180 USD for review and rework, and 100 USD for fees and refunds yields a net margin of 300 USD. After a 60 USD reserve, 240 USD remains. In a loss window, or when the reserve exhausts the remainder, the distribution base is zero.

Waterfall priorities in `waterfall.py` are configured explicitly. In the `policy.json` example, Frontier absorbs the first loss. The turnover reward applies to active capital and is halved after unlock. These scenarios are tested separately from the proportional example shown on the website.

- [From customer payment to participant share](https://aetheriop.com/docs#participant-share)
- [Settlement methodology](https://aetheriop.com/methodology)
- [Pool window calculator](https://aetheriop.com/pool-plans#rates)

## Local verification

Python 3.11 or newer and Node.js with built-in `node:test` support are required.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m pytest -q
node --test tests/simulator.test.js
```

Gateway tests use local SQLite and a stubbed provider response. CI runs on every push and in pull requests.

## Running the gateway

1. Issue a client key with `python -m gateway.auth --database gateway.sqlite issue`. Keep the printed token and key id.
2. Set the environment variables. `AETHER_PROVIDER_URL` is the HTTPS base URL of the provider API ending before `/chat/completions`, `AETHER_PROVIDER_KEY` is the provider key, and `AETHER_GATEWAY_DB` sets the SQLite path.
3. Set `AETHER_MODEL_TARIFFS` to JSON of the form `{"model-id":[1000000,2000000]}`. Each pair is the cost of one million input and output tokens in microdollars (USD × 1,000,000). The example corresponds to 1 and 2 USD per million tokens.
4. Run `python -m gateway.api`. The server listens on `127.0.0.1:8080`.

```sh
curl --fail-with-body http://127.0.0.1:8080/v1/chat/completions \
  -H "Authorization: Bearer ${AETHER_CLIENT_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{"model":"model-id","messages":[{"role":"user","content":"Summarize this task."}]}'
```

The response contains an `X-Request-ID` that can be reconciled against the `usage_entries` journal. Revoke keys with `python -m gateway.auth --database gateway.sqlite revoke KEY_ID`.

The settlement modules and the example policy run locally. The gateway records the computed cost of every request in its SQLite. The site's payment loop performs settlement under its own rules and stores the confirmation in the participant dashboard.

Licensed under [Apache-2.0](LICENSE).
