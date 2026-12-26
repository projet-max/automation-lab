# Support Inbox Triage

**Business problem:** support teams need to route incoming messages without immediately sending unreviewed replies.

## Demonstration

The n8n workflow uses seven synthetic email fixtures. It classifies messages, assigns priority, drafts a single allowlisted FAQ answer, rejects malformed events, flags duplicate IDs within the current batch, and sends every item to a human-review queue (represented by the returned records). It does not send emails or call external services.

```mermaid
flowchart LR
 A[Manual trigger] --> B[Synthetic inbox]
 B --> C[Triage and draft]
 C --> D[Review queue output]
```

## Run locally

```bash
node projects/support-inbox-triage/test.cjs
```

Requires Node.js. The test passed all seven fixture cases locally (Node.js 24.24.0), including duplicate, invalid, security, technical, billing, FAQ and general requests. All results require human review.

## Try in n8n

Import `workflow.json` into a test n8n instance, keep it inactive, and execute manually. Inspect the output of **Triage and Draft**. No credentials are required. The JavaScript logic was tested locally; the import and full execution in n8n have not yet been verified.

## Production extension

Connect Gmail or Outlook with consent and least-privilege credentials, add persistent deduplication, an approved knowledge base, structured AI classification, monitoring and a human review step. This version uses deterministic rules; no AI model is connected yet. Security keywords are illustrative and not a complete prompt-injection defense. No live client results or performance claims are made.
