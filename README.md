# Bank Day Quorum

Find the first weekday shared by selected GOV.UK holiday divisions. Operations teams can plan joint maintenance and handovers with a trace that shows each skipped date and the region that blocked it.

## Reviewer comparison

The comparison baseline is a weekday-only search. Starting on Monday `2026-12-28`, it accepts that date immediately. After the 2026 calendar is attested, `next_common_day("2026-12-28", ["england-and-wales","scotland"], 3)` is expected to skip the Boxing Day substitute holiday and return `2026-12-29`, with the holiday evidence in `skipped`. Before the first snapshot, the same input reports `calendar_missing` and the blocked date. [GOV.UK bank holidays](https://www.gov.uk/bank-holidays)

## Studio reproduction

Deploy the contract without arguments in Full Consensus. Read the example input with Finalized state, then call `refresh_year(2026, 0)`. Wait for finalization and repeat the read. On the same deployment, `next_common_day("2026-01-02", ["england-and-wales"], 4)` is expected to return January 2. Adding Scotland to the input is expected to return January 5 and list the Scottish holiday and intervening weekend.

Each validator independently fetches the official GOV.UK JSON feed and reconstructs the exact date-to-title maps for all three divisions in the requested year. It checks agreement on that normalized evidence. The contract validates regional identifiers and checks for early and late events and a plausible count as guards against obvious partial snapshots. Source coverage depends on GOV.UK. A guarded refresh replaces the snapshot and increments its revision. Missing weekday coverage stops the search at the first unknown date. Weekend decisions use the Gregorian calendar and require no snapshot.

The result models a Monday–Friday schedule plus published bank holidays. It does not establish company opening hours, local closures or legal deadlines.

## Verified Studio Dev results

The deployment and `refresh_year(2026, 0)` were finalized using wallet `0x15E7BefCf18D10563b1f4f5416C7163e879D9e19`. The attestation executed successfully and Studio showed validator agreement. Finalized reads confirmed the missing-calendar result before the write, December 29 after the write, and January 2 versus January 5 when Scotland was added.

[Contract](https://explorer-studio-next.genlayer.com/address/0x4Caf38D05263eDf321dbE3677219de8500Bc777E) · [Deployment](https://explorer-studio-next.genlayer.com/tx/0xf76e0da25f1a69d190afa617b7461af94141dbf544cdbfd70c4ffa750835b3b9) · [Finalized calendar refresh](https://explorer-studio-next.genlayer.com/tx/0x2d9958682b515a57084f0cc0a01642a936ca4ce8df9b715a1dd8ee3f2f323091)
