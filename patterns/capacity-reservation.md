---
id: capacity-reservation
name: Capacity reservation against contention windows
canonical_statement: When a shared resource is contention-priced during a known window, pre-reserve the capacity at the lower off-window price rather than bidding into the peak.
domains: [procurement, supply-chain, mechanism-design, ai-build]
created_at: 2026-06-19
applications_dir: applications/
---

# Capacity reservation against contention windows

A primitive from capacity-constrained markets. Some shared
resource — warehouse space, manufacturing time, model tokens —
is contention-priced during a known window and underutilized
outside it. Pre-reserving capacity at the off-window price
beats bidding into the peak, provided the reservation cost is
less than the expected peak premium times the probability of
needing the capacity.

## When it applies

- A known window has predictable contention and predictable
  pricing.
- The reservation can be sized close to actual need so the
  paid-for-but-unused capacity is bounded.
- The off-window price is materially below the peak price.

## When it does not apply

- The window is unpredictable. Pre-reservation is a guess.
- The reservation cost is non-refundable and the demand is
  highly variable; the expected cost of over-reservation
  exceeds the expected savings.
- Spot capacity is reliably available; the contention premium
  is rumored, not real.

## Anti-patterns

- Reserving capacity to the upper end of a forecast and
  treating the unused share as sunk; over time, the
  reservation grows to fit the budget rather than the need.
- Reserving with a counterparty whose own capacity is not
  contracted; the reservation is a promise, not a guarantee.
- Reserving capacity that the buyer cannot itself absorb
  (warehouse slots a buyer cannot fill, tokens a buyer cannot
  spend before they expire).

## Cross-domain reading

In an AI build, the same shape is an eval-budget reservation:
LLM-eval token capacity is contention-priced during a release
window. Reserving a token budget against the upcoming release
at the off-window rate is cheaper than bidding into spot at
the release. The mechanism-design lesson — size the
reservation close to the actual need — applies identically.

## A framework ceiling and a confirmed order

On November 3, Exascale ordered 16 servers under the first of two frameworks. Together they allowed up to 128. The frameworks set a unit price through March 31, 2027. The buyer committed to a quantity only when it issued an order and Compal confirmed it in writing. The second framework had no order against it at the filing date. A buyer comparing fallback suppliers should put 16 in the commitment column and ask what protects a delivery slot for the other 112. [Exascale Form 8-K, Item 1.01](https://www.sec.gov/Archives/edgar/data/2109869/000182912626012120/exascalelabs_8k.htm)

The same question applies to an evaluation budget. Strands’ November 30 CLI release lets an operator constrain a candidate relative to the baseline. A spending ceiling protects the budget. Reserving compute for a release window also requires a provider commitment to make it available then. These public examples illustrate how to read the terms. The transfer score still comes from the dated application cases. [Strands CLI 0.6.1](https://github.com/strands-agents/harness-sdk/releases/tag/harness-cli/v0.6.1)
