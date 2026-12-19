# Status

Last updated: 2026-12-20

## Current state
- Live on KDP (pen name Anya Kalloor, series The Odiyan Contracts):
  - Vow of Teeth, B0HNPFZT9M; Oath of Claws, B0HNT2V324 (ebooks; no paperback logged).
- Approved 5 Dec under the no-human-review decision (n-b7351875, n-7b01004e); gates passed,
  covers done. The KDP desk publishes from main and the Task Hub "Publish <title> on KDP" tasks:
  - Crown of Night (s02 b03, Anya Kalloor): week of 30 Nov (missed slot, goes first).
  - Bound till the Thaw (s03 b01, Mira Sangla): week of 7 Dec.
  - The Winter Oath (s03 b02, Mira Sangla): week of 14 Dec.
- KDP ledger (Sunday-UTC weeks), ebook + paperback each:
  - 29 Nov: parenting Book 1 + Crown of Night (2/2)
  - 6 Dec: parenting Book 2 + Bound till the Thaw (2/2)
  - 13 Dec: The Winter Oath (1/2)
  - 20 Dec: parenting Book 3 (1/2)
- Ready buffer full (3/3): new books start only after one goes live and is synced.
- 64 tests pass. Usage to date: about 1576 calls, 14.1M output tokens (`state/usage.csv`).

## In progress
- Nothing drafting. Queued: s03 b03, b04. s01 archived.

## Next step
- Each night run syncs live books first: when a "Publish <title> on KDP" task is done with an ASIN,
  run `factory published <id> --asin <ASIN>`. That frees the buffer, and s03 b03 starts.
- KDP desk still blocked as of 20 Dec (no Publish task done since 6 Dec: its browser can't read
  the upload files). Nothing live since Oath of Claws; 30 Nov, 7 Dec, 14 Dec slots missed.
  Next run: Sun 20 Dec night.

## Known issues
- CLAUDE.md still says the owner approves each book and confirms Publish. The 28 Nov and 5 Dec
  Task Hub decisions replace that (the KDP desk publishes). CLAUDE.md needs updating to match.
- ElevenLabs `creative_update_node` waits on an approval prompt in unattended runs. Covers now use
  `creative_generate_image` with the 2:3 framing in the prompt, then `factory cover` crops.
- S7 continuity often ends with 1-2 major errors, which are patched by hand before `factory unblock`.
- Published books still carry the critic's needs-owner fixes:
  - Vow of Teeth: ch 4, 7, 15, 23, 26, 27, 28; Oath of Claws: ch 6, 9, 12, 23
- The CLI warns that `ANTHROPIC_BASE_URL` is set in this container. Check that it doesn't route
  away from the Max plan.
- `gitops.push` fails quietly when origin/main moves. Merge origin/main and push by hand.
