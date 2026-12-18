# Core API v2 — Webhooks

> **Protocol version: V2 (BETA), testnet only.** Signed escrow-event webhooks exist only on the V2 Core API (`https://beta.api.trustlesswork.com`). V1 has no equivalent. Read [../api/v2/core-concepts.md](../api/v2/core-concepts.md) first for the read model that `data.escrow` reuses.

Everything here is verified against the published V2 webhook docs: [Introduction](https://docs.trustlesswork.com/trustless-work/v2-en/webhooks/webhooks), [Events and payload](https://docs.trustlesswork.com/trustless-work/v2-en/webhooks/events), [Process events reliably](https://docs.trustlesswork.com/trustless-work/v2-en/webhooks/reliable-processing), [Test and troubleshoot](https://docs.trustlesswork.com/trustless-work/v2-en/webhooks/testing).

---

## What it does

A webhook is a signed `POST` sent when an escrow changes on-chain. Use it to react to events without polling the API.

```text
1. Deliver  → Trustless Work POSTs a signed JSON body to your HTTPS URL
2. Verify   → Check the Standard Webhooks signature against the raw body
3. Process  → Store the event id, return 2xx, then handle the work asynchronously
```

Neither `@trustless-work/escrow` 5.x nor `@trustless-work/escrow-js` exposes webhook helpers. Consume them on a public server route. Use `listEscrowEvents` / `GET /escrows/:contractId/events` only to catch up after downtime.

---

## Register an endpoint

**[FACT]** Endpoints are created in the [Trustless Work Backoffice](https://backoffice.trustlesswork.com). No REST routes for creating, listing, updating, deleting, enabling, disabling or rotating webhook endpoints are documented. Never invent them.

1. Connect your wallet and approve the request.
2. Open **Webhooks** in the sidebar.
3. Select **Add webhook endpoint** and enter a public HTTPS URL, for example `https://your-app.com/webhooks/trustless-work`.
4. Copy the generated secret immediately.

**[SECURITY]** The secret starts with `whsec_` and appears once. Store it as `TW_WEBHOOK_SECRET` on the server. Never expose it in client-side code.

Registering an endpoint does not call your URL. Deploy the receiver before testing it.

URL rules:

- Public `https://` only. `localhost`, private addresses, and URLs with a username or password are rejected.
- Redirects are not followed. Register the final URL (`https`, no extra `www`, trailing slash as the route actually answers).
- The route must be public. Login middleware, a firewall or a CDN that blocks unsigned traffic will drop deliveries — the signature is what protects it.

**[FACT]** An endpoint is bound to one network and has an event filter. Events from another network, or types the filter excludes, are not delivered. The docs do not spell out the Backoffice filter controls.

---

## Events

| `type` | When it is sent |
| --- | --- |
| `escrow.initialized` | The escrow was created on-chain |
| `escrow.funded` | Someone funded the escrow through the contract |
| `escrow.deposited` | Tokens of the escrow's asset arrived, through the contract or by a direct transfer |
| `escrow.updated` | The escrow's properties changed |
| `escrow.milestone_status_changed` | The service provider changed the status of a milestone |
| `escrow.milestone_approved` | A milestone received an approval |
| `escrow.milestones_managed` | Milestones were added or edited (contract v2) |
| `escrow.released` | Funds were released |
| `escrow.disputed` | A dispute was opened, on the escrow or on a milestone |
| `escrow.dispute_resolved` | A dispute was resolved |
| `escrow.withdrawn` | The remaining funds were withdrawn |
| `escrow.ttl_extended` | The contract's storage lifetime was extended |

The names are the same for single-release and multi-release. New types can be added: ignore the ones you do not know and answer `2xx`.

**[ENFORCED by delivery semantics] One deposit can send two events.** Funding through the contract sends `escrow.funded` and `escrow.deposited`, with different ids and the same `data.txHash`. A direct transfer to the escrow sends only `escrow.deposited`.

To react to money arriving, use `escrow.deposited` and read the total from `data.escrow.balance`. Do not add up events.

---

## Delivery

### Headers

| Header | Value |
| --- | --- |
| `webhook-id` | Same as `id` in the body |
| `webhook-timestamp` | When this attempt was sent, in Unix seconds. Changes on every retry |
| `webhook-signature` | One or more signatures separated by a space, each as `v1,<base64>` |
| `content-type` | `application/json` |
| `user-agent` | `TrustlessWork-Webhooks/1.0` |

### Body

```json
{
  "id": "5e9c4b1f-8f2a-4b6e-9d3c-0a1b2c3d4e5f",
  "type": "escrow.deposited",
  "timestamp": "2026-12-07T15:04:05.000Z",
  "data": {
    "network": "testnet",
    "contractId": "CB3K...GQLU",
    "platformId": "8c1d9a44-5f27-4f0b-9a3e-71b0c2d5e604",
    "rawKind": "token_transfer",
    "sourceType": "deposit",
    "txHash": "91f0...c2aa",
    "ledgerSeq": 123456,
    "txIndex": 4,
    "eventIndex": 0,
    "escrow": {
      "network": "testnet",
      "contractId": "CB3K...GQLU",
      "type": "single-release",
      "contractVersion": "v2",
      "apiVersion": null,
      "status": "active",
      "anomalies": [],
      "amount": "250.5",
      "balance": "250.5",
      "asset": {
        "name": "USDC",
        "address": "GBBD...LLA5",
        "contractId": "CBIE...DAMA",
        "decimals": 7,
        "resolved": true
      },
      "lastLedgerSeq": "123456",
      "createdAt": "2026-12-01T09:30:02.114Z",
      "updatedAt": "2026-12-07T15:04:06.480Z",
      "firstLedgerClosedAt": "2026-12-01T09:30:00.000Z",
      "lastLedgerClosedAt": "2026-12-07T15:04:05.000Z",
      "snapshot": {
        "engagementId": "ORDER-1042",
        "title": "Website redesign",
        "milestones": [{ "description": "Final delivery", "status": "pending" }]
      }
    }
  }
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | Id of the event. The same on every retry, and equal to the `webhook-id` header |
| `type` | string | One of the events above |
| `timestamp` | string | When it happened on-chain, not when it was sent |
| `data.network` | string | Stellar network of the escrow, such as `testnet` |
| `data.contractId` | string | On-chain address of the escrow (`C…`) |
| `data.platformId` | string | Your platform |
| `data.rawKind` | string | Internal name of the contract event. Use `type` instead |
| `data.sourceType` | `"event"` \| `"deposit"` | `event` for a contract event, `deposit` for a token transfer |
| `data.txHash` | string or null | Transaction that caused the event |
| `data.ledgerSeq`, `data.txIndex`, `data.eventIndex` | number | Position of the event on the chain. Use the three together to order events |
| `data.escrow` | object or null | The escrow, as described below |

---

## The escrow: `data.escrow`

It has the same fields as `escrow` in `GET /escrows/:contractId` — the **read model** (surface 2 in [core-concepts.md](../api/v2/core-concepts.md#two-read-surfaces--do-not-confuse-them)). You normally do not need to call the API after a webhook.

- Amounts are decimal strings in token units: `"250.5"` is 250.5 USDC. Use a decimal library, not floats. These are **not** operate-payload numbers.
- `snapshot` is the full contract state: roles, milestones, approvals and disputes. Its shape depends on the escrow type.
- `snapshot.engagementId` is the id you chose when you deployed the escrow. Use it, or `contractId`, to find the matching record in your database.
- `lastLedgerSeq` is a **string**, while `data.ledgerSeq` is a **number**.

Two cases to handle:

**It is the current state, not a photo of the event.** The escrow is read again each time the delivery is sent, so a retry can carry newer data than the first attempt. Read what happened from `type`, and the state from `data.escrow`.

**It can be `null`.** If the escrow could not be read when the event was sent, you still receive the event. Request it with `GET /escrows/{contractId}`.

The body does not say which milestone changed or how much was deposited. Compare `data.escrow.snapshot` with the state you had, or read `GET /escrows/{contractId}/deposits` for the deposits.

---

## TypeScript types

```typescript
export type TrustlessWorkEventType =
  | "escrow.initialized"
  | "escrow.funded"
  | "escrow.deposited"
  | "escrow.updated"
  | "escrow.milestone_status_changed"
  | "escrow.milestone_approved"
  | "escrow.milestones_managed"
  | "escrow.released"
  | "escrow.disputed"
  | "escrow.dispute_resolved"
  | "escrow.withdrawn"
  | "escrow.ttl_extended";

export interface TrustlessWorkEvent {
  id: string;
  type: TrustlessWorkEventType;
  timestamp: string;
  data: {
    network: string;
    contractId: string;
    platformId: string;
    rawKind: string;
    sourceType: "event" | "deposit";
    txHash: string | null;
    ledgerSeq: number;
    txIndex: number;
    eventIndex: number;
    escrow: TrustlessWorkEscrow | null;
  };
}

export interface TrustlessWorkEscrow {
  network: string;
  contractId: string;
  type: string | null;
  contractVersion: string | null;
  apiVersion: string | null;
  status: string | null;
  anomalies: string[];
  amount: string | null;
  balance: string;
  asset: {
    name: string | null;
    address: string | null;
    contractId: string | null;
    decimals: number;
    resolved: boolean;
  } | null;
  /** A string here, while data.ledgerSeq is a number. */
  lastLedgerSeq: string;
  createdAt: string;
  updatedAt: string;
  firstLedgerClosedAt: string | null;
  lastLedgerClosedAt: string | null;
  snapshot: Record<string, unknown> | null;
}
```

---

## Verify the signature

The scheme is [Standard Webhooks](https://www.standardwebhooks.com/). Prefer the `standardwebhooks` library. Verify the **raw request body** before parsing JSON. In Express, `express.json()` must not run before this route.

**[SECURITY]** Reject the delivery if `webhook-timestamp` is more than 5 minutes away from your clock.

Without a library:

1. Take the text after `whsec_` in your secret and decode it from base64. That is the key.
2. Join `webhook-id`, `webhook-timestamp` and the raw body with dots: `{id}.{timestamp}.{body}`.
3. Compute the HMAC-SHA256 of that text with the key, and encode it in base64.
4. Split `webhook-signature` by spaces. Accept the delivery if any item equals `v1,` followed by your result. Compare in constant time.
5. Reject it if `webhook-timestamp` is more than 5 minutes away from your clock.

```javascript
import { createHmac, timingSafeEqual } from "node:crypto";

export function isValidSignature(secret, headers, rawBody) {
  const id = headers["webhook-id"];
  const timestamp = headers["webhook-timestamp"];
  const signatures = headers["webhook-signature"];
  if (!id || !timestamp || !signatures) return false;

  const age = Math.abs(Date.now() / 1000 - Number(timestamp));
  if (!(age <= 300)) return false;

  const key = Buffer.from(secret.replace(/^whsec_/, ""), "base64");
  const expected = createHmac("sha256", key)
    .update(`${id}.${timestamp}.${rawBody}`)
    .digest();

  return signatures.split(" ").some((item) => {
    const [version, value] = item.split(",");
    if (version !== "v1" || !value) return false;
    const received = Buffer.from(value, "base64");
    return (
      received.length === expected.length && timingSafeEqual(received, expected)
    );
  });
}
```

---

## Receiver

Save the event, answer `2xx` within 15 seconds, then do the work. In Next.js App Router, read the raw body with `await req.text()` before verifying.

```javascript
import express from "express";
import { isValidSignature } from "./verify.js";

const app = express();

app.post(
  "/webhooks/trustless-work",
  express.raw({ type: "application/json" }),
  async (req, res) => {
    const rawBody = req.body.toString("utf8");
    if (!isValidSignature(process.env.TW_WEBHOOK_SECRET, req.headers, rawBody)) {
      return res.sendStatus(401);
    }

    const event = JSON.parse(rawBody);

    try {
      await saveEventId(event.id); // unique constraint on id
    } catch (err) {
      if (isUniqueViolation(err)) return res.sendStatus(204); // already processed
      throw err;
    }

    res.sendStatus(204);
    queueWork(event); // after the response
  },
);
```

`saveEventId` / `isUniqueViolation` / `queueWork` are your persistence and job layer — the unique constraint on `id` is the documented requirement, not a particular store.

---

## Processing rules

### Repeated events

Every event is delivered **at least once**, so the same one can arrive twice. Save the `id` with a unique constraint and skip it when it already exists. Keep those ids: a retry can arrive days after the first attempt.

Two different events can also describe the same deposit. See Events.

### Order

Events can arrive out of order. If the order matters, sort by `data.ledgerSeq`, then `data.txIndex`, then `data.eventIndex`.

To keep a copy of the escrow up to date, do not depend on the order at all: save `data.escrow` only when it is as recent as what you have.

```typescript
function isAsRecent(incoming: { lastLedgerSeq: string }, savedLedgerSeq: bigint) {
  return BigInt(incoming.lastLedgerSeq) >= savedLedgerSeq;
}
```

If `data.escrow.lastLedgerSeq` is lower than `data.ledgerSeq`, the escrow you received is from before the event. The next event brings newer state, or you can request it with `GET /escrows/{contractId}`.

---

## Retries and responses

Any answer other than `2xx`, including a redirect, counts as a failure. So does taking more than 15 seconds.

| Attempt | Wait after the previous one |
| --- | --- |
| 1 | Sent a few seconds after the event |
| 2 | 1 minute |
| 3 | 5 minutes |
| 4 | 30 minutes |
| 5 | 2 hours |
| 6 | 12 hours |
| 7 and 8 | 24 hours each |

The times are approximate. After the eighth attempt, the event is not sent again automatically.

| You answer | What happens |
| --- | --- |
| `2xx` | Delivered |
| `429` or `503` with `Retry-After` | The next attempt waits at least that long, up to one day |
| `410 Gone` | The endpoint is **disabled immediately**. Use it only to stop receiving events |
| Anything else | Retried with the table above |

Do not answer an error for an event you do not need: it would be retried for days. Answer `2xx` and ignore it.

---

## Downtime

A short outage recovers by itself through the retries. An endpoint that keeps failing for days is disabled automatically. Fix it and enable it again in the Backoffice.

While an endpoint is disabled, new events are not stored for it, and the ones that were waiting are cancelled. Enabling it does not send them again. To catch up, read the history of each escrow with `GET /escrows/{contractId}/events` (`listEscrowEvents` in the SDKs).

---

## Rotate the secret

Rotate it if it may have leaked. For the next 24 hours, each delivery is signed with both the new and the previous secret, so nothing fails while you switch:

1. Rotate the secret in the Backoffice and copy the new one.
2. Replace `TW_WEBHOOK_SECRET` and redeploy, within 24 hours.

The Standard Webhooks libraries already accept a delivery when any of its signatures matches.

---

## When no event is sent

- The escrow does not belong to your platform. Deploy it with an API key of that platform.
- The endpoint was disabled when it happened.
- Someone sent the escrow a token that is not its own asset.
- The remaining funds of a single-release **contract v1** escrow were withdrawn: that contract does not report it.

---

## Testing

You do not need an escrow or a registered URL to send yourself a signed event. The script signs exactly as Trustless Work does.

```bash
echo "TW_WEBHOOK_SECRET=whsec_$(openssl rand -base64 24)"
```

```javascript
import { randomUUID } from "node:crypto";
import { Webhook } from "standardwebhooks";

const url = process.argv[2] ?? "http://localhost:3000/webhooks/trustless-work";
const id = process.argv[3] ?? randomUUID();
const now = new Date();

const body = JSON.stringify({
  id,
  type: "escrow.initialized",
  timestamp: now.toISOString(),
  data: {
    network: "testnet",
    contractId: "CTEST",
    platformId: randomUUID(),
    rawKind: "tw_init",
    sourceType: "event",
    txHash: null,
    ledgerSeq: 1,
    txIndex: 0,
    eventIndex: 0,
    escrow: null,
  },
});

const response = await fetch(url, {
  method: "POST",
  headers: {
    "content-type": "application/json",
    "webhook-id": id,
    "webhook-timestamp": String(Math.floor(now.getTime() / 1000)),
    "webhook-signature": new Webhook(process.env.TW_WEBHOOK_SECRET).sign(id, now, body),
  },
  body,
});

console.log(response.status, "webhook-id:", id);
```

With `TW_WEBHOOK_SECRET` set to the same value:

```bash
node send-test-webhook.mjs
```

You should see `204`. Then check the other cases:

| Try this | You should get |
| --- | --- |
| Run it again with the same URL and the printed id as arguments | `2xx`, and nothing new saved |
| Run it with a different `TW_WEBHOOK_SECRET` | `401` |

Trustless Work only sends to public `https://` addresses, so `localhost` is rejected for real events. A tunnel gives your local server a public URL, for example with [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare/):

```bash
cloudflared tunnel --url http://localhost:3000
```

Register the `https://…trycloudflare.com` address it prints, followed by your path, and use the secret of that endpoint. The address changes each time you start the tunnel. Delete the endpoint when you finish.

---

## Troubleshooting

### Every delivery answers 401

- The body was parsed before verifying it. Verify the raw text, not `JSON.stringify(req.body)`.
- The secret is from another endpoint or network, or is missing a part. It starts with `whsec_`.
- The application was not restarted after changing the variable.
- The server's clock is more than 5 minutes off.

### Nothing arrives

- The escrow belongs to another platform. Deploy it with an API key of the platform that owns the endpoint.
- The endpoint is registered for another network.
- The endpoint is disabled, or its event filter leaves that event out.
- Your login middleware, firewall or CDN blocks the request.

### The URL is rejected

It must be a public `https://` address with no username or password. `localhost` and private addresses are not accepted.

### Deliveries fail although the route exists

- It redirects. Register the final URL.
- It takes longer than 15 seconds. Save the event, answer, and work afterwards.
- The HTTPS certificate is expired, self-signed or for another host.
- The route accepts `GET` but not `POST`, or asks for a CSRF token.

### The same thing happens twice

- The `id` is not saved with a unique constraint.
- `escrow.funded` and `escrow.deposited` are both treated as a new deposit.

### The escrow looks out of date

`data.escrow` can be from just before the event. Compare `lastLedgerSeq` as explained in Order.

---

## SDK note

Neither `@trustless-work/escrow` 5.x nor `@trustless-work/escrow-js` verifies signatures or receives deliveries. Catch-up after downtime is `listEscrowEvents(contractId)` / `useListEscrowEvents`. See [../js-sdk/js-sdk.md](../js-sdk/js-sdk.md) and [../react-sdk/v2/react-sdk.md](../react-sdk/v2/react-sdk.md).
