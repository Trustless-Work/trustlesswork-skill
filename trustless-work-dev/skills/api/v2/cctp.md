# Core API v2 — Cross-Chain Payouts (CCTP)

> **Protocol version: V2 (BETA), testnet only.** Cross-chain payouts exist only on V2 escrows deployed from a CCTP-enabled contract. V1 has no equivalent. Read [core-concepts.md](core-concepts.md) first for the build/sign/submit pattern, and [../../protocol/v2.md](../../protocol/v2.md) §6 for the contract rules.

Everything here is verified against the contract (`*-develop-v2-cctp` branches), the Core API and the published SDKs.

---

## What it does

The **receiver** can choose to get their share of the release in native USDC on another chain instead of on Stellar. At release, the escrow contract burns the receiver's share through Circle's **Cross-Chain Transfer Protocol (CCTP)** on Stellar, and Circle's **Forwarding Service** mints it on the destination chain. The receiver signs nothing on the destination chain and needs no gas token there.

The escrow, its roles, approvals, milestones and disputes stay on Stellar. What crosses is the receiver's release payout and, separately, any dispute or withdraw entry the dispute resolver sends to another chain ([below](#dispute-and-withdraw-payouts)).

```text
1. Receiver registers a destination   → POST .../cross-chain-destination, signed by the receiver
2. The escrow runs as usual           → fund, approve, release: nothing changes for the other roles
3. Release signer releases            → same release call as always
4. Contract pays the fees on Stellar  → Trustless Work fee and platform fee
5. Contract burns the receiver share  → Circle CCTP, Standard Transfer, forwarding hook
6. Circle attests and mints           → native USDC on the destination chain
```

**Design rule [ENFORCED]: only the receiver decides where they get paid; the release signer only decides when.** No other role can set, change or clear the destination.

---

## Destination domains

`destinationDomain` is Circle's CCTP domain. The API and the contract accept exactly these:

| Domain | Chain | `recipientAddress` | Testnet network |
| --- | --- | --- | --- |
| `0` | Ethereum | `0x…` EVM address | Ethereum Sepolia |
| `1` | Avalanche | `0x…` | Avalanche Fuji |
| `2` | OP Mainnet | `0x…` | OP Sepolia |
| `3` | Arbitrum | `0x…` | Arbitrum Sepolia |
| `5` | Solana | base58 **wallet** address | Solana Devnet |
| `6` | Base | `0x…` | Base Sepolia |
| `7` | Polygon PoS | `0x…` | Polygon Amoy |

Domain `4` (Noble) and Stellar's own domain (`27`) are rejected.

**Solana:** pass the regular wallet address. The API derives that wallet's USDC Associated Token Account and stores it as the mint recipient — a wallet address is not a token account, and minting to it fails. Because of this, `GET` returns the **token account**, not the wallet you sent.

---

## Endpoints

| Operation | Method | Path | Signer |
| --- | --- | --- | --- |
| Set destination | POST | `/escrow/{type}/v2/cross-chain-destination` | the receiver |
| Clear destination | POST | `/escrow/{type}/v2/cross-chain-destination/clear` | the receiver |
| Get destination (single) | GET | `/escrow/single-release/v2/cross-chain-destination/:contractId` | — |
| Get destination (multi) | GET | `/escrow/multi-release/v2/cross-chain-destination/:contractId/:milestoneIndex` | — |
| Fee quote | GET | `/cctp/fee-quote/:destinationDomain` | — |
| Transfer status | GET | `/cctp/attestation/:burnTxHash` | — |

`{type}` is `single-release` or `multi-release`. `x-api-key` on every call, as always. Set and clear are writes: build → sign with the **receiver's** wallet → `POST /stellar/send-transaction`.

### Set destination

Single-release — the signer must be `roles.receiver`:

```json
{
  "contractId": "C...",
  "receiver": "G...",
  "destinationDomain": 6,
  "recipientAddress": "0x18C385B1748ae257179483564A5FB11bc5C18Ab7"
}
```

Multi-release — per milestone; the signer must be that milestone's `receiver`. Add `milestoneIndex`, a **non-negative integer** (a number, unlike V1's string index):

```json
{
  "contractId": "C...",
  "receiver": "G...",
  "milestoneIndex": 0,
  "destinationDomain": 5,
  "recipientAddress": "<solana-wallet-base58>"
}
```

Response — the usual build shape plus the fee estimate:

```json
{ "unsignedXdr": "AAAA...", "txHash": "...", "estimatedFeeUsdc": 0.0534 }
```

`estimatedFeeUsdc` is Circle's forwarding fee for that route at build time. Show it to the receiver before they sign. It is a snapshot, not a locked price.

**There is no fee field in the request.** The API reads Circle's live quote and writes the fee ceiling (`max_fee`) into the transaction itself; the receiver approves it by signing. Never add a `maxFee` to the payload.

Setting again replaces the previous destination.

### Clear destination

Reverts the payout to Stellar. Same body as set, without `destinationDomain` and `recipientAddress` (`contractId`, `receiver`, plus `milestoneIndex` on multi-release). Returns `{ unsignedXdr, txHash }`. Clearing when nothing is registered succeeds on-chain.

### Get destination

Returns the registered destination, or JSON **`null`** when there is none — `null` means the payout goes to Stellar:

```json
{ "destinationDomain": 6, "recipient": "0x18c385b1748ae257179483564a5fb11bc5c18ab7" }
```

The field is `recipient`, not `recipientAddress`. EVM addresses come back lowercase, so compare them case-insensitively. For Solana it is the USDC token account (see above).

### Fee quote

`GET /cctp/fee-quote/6` → `{ "destinationDomain": 6, "estimatedFeeUsdc": 0.0534 }`

Circle's current forwarding fee for a chain, without building anything. Use it to show costs before the receiver picks a chain.

### Transfer status

`GET /cctp/attestation/:burnTxHash` — `burnTxHash` is the hash of the **release** transaction on Stellar (`txHash` from `send-transaction`).

```jsonc
{
  "status": "complete",        // "pending" until Circle attests the burn
  "message": "0x...",          // CCTP message, when complete
  "attestation": "0x...",      // Circle's signature, when complete
  "forwardTxHash": "0x...",    // mint tx on the destination chain, once forwarded
  "feeExecuted": "53400"       // fee Circle charged, in USDC minor units (6 decimals)
}
```

The mint is done when `forwardTxHash` is present. Attestation and forwarding are asynchronous: poll, do not expect it in the release response.

### Dispute and withdraw payouts

The dispute resolver can pay any entry of `resolve-dispute` or `withdraw-remaining-funds` on another chain. They choose per entry when they build the transaction. Nothing is stored in the escrow, and the receiver's registered destination plays no part. An entry with `crossChain` takes no Stellar `address`:

```jsonc
{
  "contractId": "C...",
  "disputeResolver": "G...",
  "distributions": [
    { "address": "G...", "amount": 600 },
    {
      "amount": 400,
      "crossChain": {
        "destinationDomain": 6,
        "recipientAddress": "0x18C385B1748ae257179483564A5FB11bc5C18Ab7"
      }
    }
  ]
}
```

Multi-release `resolve-dispute` adds `milestoneIndexes` as usual. The flow is the same build → sign with the dispute resolver → `POST /stellar/send-transaction`.

- `destinationDomain` and `recipientAddress` follow the [domain table](#destination-domains). For Solana, pass the wallet address.
- **At most 5** cross-chain entries per transaction. The other `distributions` rules (max 50 entries, the sum) count every entry.
- **Fees:** the Trustless Work and platform fees come out of each entry on Stellar, as for any distribution. The API sizes each entry's Circle fee ceiling from the live quote; it can't exceed 10% of what that entry receives after fees.
- **7 → 6 decimals:** the 7th-decimal remainder of a cross-chain entry goes to the escrow's platform address on Stellar.
- **No trustline** is needed for a cross-chain entry.
- **Transfer status:** each cross-chain entry is its own CCTP burn inside the resolve or withdraw transaction. `GET /cctp/attestation/:burnTxHash` reports only the first CCTP message of a transaction, so with several cross-chain entries the others don't show there.

---

## Rules

All **[ENFORCED]** by the contract unless marked otherwise.

- **Only the receiver** sets or clears the destination. In multi-release, only that milestone's receiver, and each milestone has its own destination.
- **The release call does not change.** `release-funds` and `approve-and-release-milestones` route the receiver's share automatically when a destination is registered.
- **Only the receiver's share crosses.** The Trustless Work fee and the platform fee are paid on Stellar before the burn.
- **Disputes and withdrawals ignore the registered destination.** In `resolve-dispute` and `withdraw-remaining-funds` the dispute resolver chooses per entry: Stellar `address`, or `crossChain` ([above](#dispute-and-withdraw-payouts)).
- **USDC only.** The contract asks Circle's TokenMessengerMinter whether it can burn the escrow token. Any other asset (EURC included) is rejected with `ESCROW_CCTP_UNSUPPORTED_BURN_TOKEN`.
- **Fee cap: 10%.** The fee ceiling can't exceed 10% of the escrow amount (single-release) or the milestone amount (multi-release). Small amounts to expensive chains are rejected before signing with `CCTP_MAX_FEE_EXCEEDS_CAP`. Ethereum L1 is far more expensive than the L2s — check the fee quote.
- **Fees come out of the minted USDC** on the destination chain. The receiver gets the burned amount minus Circle's fee.
- **7 → 6 decimals.** Stellar USDC has 7 decimals and CCTP 6. On release, the 7th-decimal remainder is paid to the receiver on Stellar; on a cross-chain dispute or withdraw entry, to the platform. Nothing stays locked.
- **Edits clear the destination.** Single-release: an `update` that changes `roles.receiver`, `amount` or `trustline` removes it. Multi-release: a `trustline` change removes every milestone's destination, and a `manage-milestones` amount edit removes that milestone's. The receiver must register again. (Edits are only possible before the first `fund` anyway.)
- **No state check on set/clear.** The contract accepts them at any time; the destination only matters at the next release.
- **[FACT]** Only escrows deployed from a CCTP-enabled factory have these functions. Any other v2 escrow returns **409 `CCTP_NOT_SUPPORTED_BY_ESCROW`**.
- **[SECURITY]** A wrong `recipientAddress` sends the money to the wrong place on another chain, and no role in the escrow can recover it. Let the receiver confirm the chain and address before signing.

---

## Errors

Raised by the contract during simulation, mapped by the API:

| Code | Status | Meaning |
| --- | --- | --- |
| `ESCROW_CCTP_INVALID_DESTINATION_DOMAIN` | 422 | Domain is not a supported CCTP destination |
| `ESCROW_CCTP_INVALID_RECIPIENT` | 422 | Recipient is empty (all-zero bytes) |
| `ESCROW_CCTP_ONLY_RECEIVER_CAN_SET_DESTINATION` | 409 | Signer is not the escrow (or milestone) receiver |
| `ESCROW_CCTP_DESTINATION_NOT_SET` | 404 | No destination registered (the GET endpoints turn this into `null`) |
| `ESCROW_CCTP_MAX_FEE_EXCEEDS_CAP` | 422 | Fee above 10% of the escrow or milestone amount |
| `ESCROW_CCTP_UNSUPPORTED_BURN_TOKEN` | 422 | Circle cannot burn the escrow token (only USDC) |
| `ESCROW_CCTP_MESSENGER_REJECTED` | — | Circle's TokenMessengerMinter rejected the call |
| `ESCROW_TOO_MANY_CROSS_CHAIN_PAYOUTS` | 422 | More than 5 cross-chain entries in one dispute or withdraw |
| `ESCROW_CROSS_CHAIN_INVALID_DESTINATION_DOMAIN` | 422 | A cross-chain entry uses an unsupported domain |
| `ESCROW_CROSS_CHAIN_INVALID_RECIPIENT` | 422 | A cross-chain entry has an empty recipient |
| `ESCROW_CROSS_CHAIN_MAX_FEE_EXCEEDS_CAP` | 422 | A cross-chain entry's fee is above 10% of what it receives after fees |
| `ESCROW_CROSS_CHAIN_UNSUPPORTED_BURN_TOKEN` | 422 | Circle cannot burn the escrow token, so no entry can cross (only USDC) |

Returned by the API before reaching the contract:

| Code | Status | Meaning |
| --- | --- | --- |
| `CCTP_NOT_SUPPORTED_BY_ESCROW` | 409 | The escrow was not deployed from a CCTP-enabled factory |
| `CCTP_INVALID_DESTINATION_DOMAIN` | 422 | Domain outside `0, 1, 2, 3, 5, 6, 7` |
| `CCTP_INVALID_RECIPIENT` | 422 | Address does not match the destination chain's format |
| `CCTP_MAX_FEE_EXCEEDS_CAP` | 422 | Circle's live quote is above the 10% cap for this amount |
| `CCTP_MILESTONE_NOT_FOUND` | 422 | `milestoneIndex` does not exist (multi-release) |
| `CCTP_TOO_MANY_CROSS_CHAIN_PAYOUTS` | 422 | More than 5 `crossChain` entries in `distributions` |
| `CCTP_FORWARDING_FEE_UNAVAILABLE` | 503 | Circle returned no forwarding fee for this route |
| `CCTP_IRIS_ERROR` / `CCTP_IRIS_UNREACHABLE` | 503 | Circle's API failed or did not answer |

Branch on `code`, never on `message`.

---

## SDK equivalents

| JS SDK (`client.rest.…`) | React hook | Endpoint |
| --- | --- | --- |
| `setCrossChainDestination(payload, type)` | `useSetCrossChainDestination` | set |
| `clearCrossChainDestination(payload, type)` | `useClearCrossChainDestination` | clear |
| `getCrossChainDestination(params, type)` | `useGetCrossChainDestination` | get |
| `getCctpFeeQuote(destinationDomain)` | `useGetCctpFeeQuote` | fee quote |
| `getCctpAttestation(burnTxHash)` | `useGetCctpAttestation` | transfer status |

Available from `@trustless-work/escrow-js@1.0.0-beta.3` and `@trustless-work/escrow@5.0.0-beta.3`. See [../../js-sdk/js-sdk.md](../../js-sdk/js-sdk.md) and [../../react-sdk/v2/react-sdk.md](../../react-sdk/v2/react-sdk.md).

For dispute and withdraw payouts, `resolveDispute` / `withdrawRemainingFunds` (`useResolveDispute` / `useWithdrawRemainingFunds`) take a `Distribution` with an optional `crossChain` (`CrossChainPayout`); `address` is optional on those entries. These types need `@trustless-work/escrow-js@1.0.0-beta.4` and `@trustless-work/escrow@5.0.0-beta.4`.
