# Freight forwarding AI automation — demo bundle

Built for the Upwork job "AI Automation & Agent Developer for Freight Forwarding & Logistics"
(Toronto, CAN · $300 fixed · ongoing).

## What's here

| File | What it is |
|---|---|
| `PROPOSAL.md` | Two cover-letter versions plus a read on the job and what to check before sending |
| `n8n-01-document-ingestion.json` | Importable n8n workflow — mailbox → OCR → LLM extraction → guardrails → TMS or human review |
| `n8n-02-carrier-events.json` | Importable n8n workflow — carrier webhooks → dedupe → DCSA normalisation → exception rules → client update |
| `guardrail-engine.js` | The validation engine, standalone. Byte-identical to the copy embedded in workflow 01; cross-checked to reproduce every finding on the demo page |

The live demo is published separately as an artifact — that link is what goes in the proposal.

## The guardrails

Nine rule families, all deterministic. No model is asked whether a shipment is releasable.
`ISO6346-CHK` runs once per container per document, so the sample file produces ten findings
from these nine rules.

| Code | Checks |
|---|---|
| `ISO6346-CHK` | Container check digit on every container on every document. Auto-corrects only when a trusted document confirms the corrected number |
| `CI-SUM` | Commercial invoice line items against the declared total |
| `WT-XDOC` | Gross weight, B/L vs packing list, 2% tolerance, with a pallet-tare hypothesis when the delta is a clean multiple of 40 kg |
| `QTY-XDOC` | Piece and carton counts across invoice and packing list |
| `HS-FMT` | HS code format (classification stays with the licensed broker) |
| `INCO-FRT` | Freight term against incoterm — catches the prepaid/collect double-bill |
| `PARTY-MATCH` | Consignee consistency across documents |
| `CONF-FLOOR` | Any field below 0.85 confidence goes to review, never to the TMS |
| `LFD-RISK` | Last free day and demurrage exposure |

Verdicts roll up to `clean` / `pass_with_warnings` / `review` / `blocked`. Only `clean` and
`pass_with_warnings` reach the TMS unattended.

## Running the engine

```bash
node --check guardrail-engine.js     # syntax
```

It's written as an n8n Code node in **Run Once for Each Item** mode (reads `$input.item.json`,
returns a single `{json}`). To run it outside n8n, replace that one line with your own payload. The expected input shape is
`{ bol, invoice, packing, arrival, field_confidence[] }` — see the top of the file.

## Importing the workflows

n8n → Workflows → Import from File. Credentials are referenced but not included; you'll need:

- Gmail OAuth (or swap the trigger for IMAP/SFTP)
- Azure Document Intelligence endpoint + key (`AZURE_DI_ENDPOINT`)
- Anthropic API key, as a header auth credential
- Postgres
- Slack bot token
- `TMS_BASE_URL` for whichever TMS the client is on

`$vars.EXTRACTION_TOOL` holds the JSON schema passed to the model as a forced tool call —
define it per document type in n8n's variables.

## Sample data

The demo file is synthetic but internally consistent: container numbers are ISO 6346-valid,
line items sum correctly to the figures the guardrails compare against, and the deliberate
errors (invoice overstated by USD 300.00, a check digit misread, a 360 kg weight gap that is
exactly 9 pallets) are there so the guardrails have something real to catch.
