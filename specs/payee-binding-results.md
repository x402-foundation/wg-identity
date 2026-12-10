# Reporting payee binding across methods

Drafted on #52 with RWA-ID (payee-name, #36). Uses the result vocabulary from #42.

**Scope.** This text covers how a client reports the binding between the origin it contacted and a quoted `payTo` when more than one binding method exists. It doesn't define the methods. Payout proof (x402-foundation/x402#4524) and payee-name (#36) keep their own specs, and any future method can join by publishing its mapping.

**One result per method, in #42's words.** For each accept it checks, a verifier reports one result per binding method it ran: `bound`, `excluded` or `inconclusive`, with the method's own outcome and detail kept next to it. Results are never merged into one. The mappings:

| payout proof | #42 |
|---|---|
| `verified` (with `held` while inside the hold) | `bound` |
| `mismatch` | `excluded` |
| `absent`, `malformed`, `unchecked`, `forwarded` | `inconclusive` |

| payee-name | #42 |
|---|---|
| `payee-bound` | `bound` |
| `payto-not-listed` (the name lists payees for this network) | `excluded` |
| `payto-not-listed` with "none listed", `origin-not-listed`, `name-in-grace`, `no-records`, `resolution-failed`, `unsupported-name`, `name-not-normalized`, `name-expired` | `inconclusive` |

`forwarded` is `inconclusive` because the host isn't vouching for the address as its own, only that it pays on someone's behalf. A method's own verdict can be stricter than its #42 mapping: payee-name's verdict stays `false` for `origin-not-listed`, `name-not-normalized` and `name-expired`, and a client shows a name only after `payee-bound`, never the declared name in its place.

**Disagreement.** When methods disagree about the same `payTo`, for example DNS says `verified` and the name says `payto-not-listed`, both are reported as they are. A client that requires every method it checks to bind holds the payment. No method outranks another, and the client doesn't pick a winner.

**Completeness.** `excluded` may only come from a set that is complete and current, as #42 requires. Each method's set is complete for a scope it defines: for payout proof, a chain family (a seller paying out on two networks in the same family to different addresses lists both); for payee-name, a network (the name's `addr(coinType)` for that chain plus its `org.x402.payto` entries for that network, with the default EVM address `addr(0x80000000)` (ENSIP-19) standing in on an `eip155` network that has no address record of its own). A quote outside every scope the method lists anything for is `inconclusive`, never `excluded`.

**Parties a binding depends on.** A payout-proof record on example.com also covers api.example.com. A subname whose parent can still rewrite it depends on that parent (`parent_can_control`), and a name whose resolver can answer through CCIP-Read depends on the gateway signer the owner chose (`extended_resolver`). Each is reported as detail next to `bound`, not as a different result.

**One hold rule.** A verifier that can date when an address first became bound SHOULD hold a newly bound address for a period before paying it (Settle Watch uses 72 hours), because a takeover of the anchor looks exactly like an honest change at first. It may date the address from its own history, a monitor's, or the method's own evidence: for an ENS name, the latest of the record's `AddressChanged` / `TextChanged` event and the name's last resolver or alias change (`NewResolver` on the ENSv1 registry, `ResolverUpdated` or `AliasChanged` in ENSv2), since a name moved to another resolver can resolve to a new address with no record event at all. A held address is still `bound`. It's reported as `bound` with `held` and its reason, the hold is recorded and reported to the operator, and a retry never resubmits the payment. A verifier that can't date the address, with no history and no event (for example a name resolved through CCIP-Read), says so rather than holding forever or passing silently. A planned rotation never meets the hold: add the new address next to the old one (for payee-name, in `org.x402.payto` beside the existing `addr` record, since `addr` holds one address per coin type), wait out the hold, switch `payTo`, then remove the old one (for payee-name, from both the chain's `addr` record and the default EVM address if it holds it). The new address can stay in `org.x402.payto`: moving it into `addr` later is a new `AddressChanged`, which starts the hold again.

**Discovery name.** Register `_x402-payto` under RFC 8552, next to `_x402`.

**Required test cases.** Bound by both methods. The conflict above (one `bound`, one `excluded`, payment held). A held address (`bound` with `held`, payment held, no resubmission on retry). A name whose resolver changed inside the hold period, held whatever its record events say. An address that can't be dated (reported as such). A record on a parent domain covering a subdomain quote. A quote outside every scope the method lists anything for (`inconclusive`). The payout-proof vectors cover the last one; a signed record read from a parent domain isn't in them yet.
