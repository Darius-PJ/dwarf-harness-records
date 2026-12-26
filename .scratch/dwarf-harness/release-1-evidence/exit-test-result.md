# DwarfHarness Release 1 exit test

- Finished: 23 Dec 2026 22:40
- DwarfHarness build: c15c035ee3e1
- Project: C:\Users\darius.jones\Documents\PROJECTS\Athena
- Spending: spent $0.005053, still reserved $0.47, 17 model calls

| Item | Check | Your answer | Evidence |
|---|---|---|---|
| 1 | Set up a colony | pass | doctor sound at ledger position 205; 58 changes applied |
| 2 | Add two agents | pass | 2 General work and 2 Work contexts listed on attach |
| 3 | Give each a task | pass | turns 01a2a611-436b-747e-b1aa-5c7441c5ad44 and 01a2a613-aa5c-7f86-a5bd-d08546db5107 finished |
| 4 | Close the terminal and reattach | pass | turn 01a2a611-436b-747e-b1aa-5c7441c5ad44 was still going, and the new window shows it |
| 5 | Land one passing change | pass | request 01a2a614-71ca-73d5-aa7c-7a0383a6e47d accepted; main moved from 60f1bec3 to 23555974 |
| 6 | See a failing change refused with its output | pass | request 01a2a616-1a95-73c9-9fe9-fab6a4c72300 refused, required_check_failed; main did not move |
| 7 | Read the spend | pass | spent $0.005053, still reserved $0.47, 17 model calls |
| 8a | Recover from a killed host | pass | turn 01a2a619-0c72-7e7f-990d-36381b7f5fb4 cut off; new turn 01a2a61d-ee4c-7f73-87d9-72fa84c71895 finished after the restart |
| 8b | Recover from a provider outage | pass | turn 01a2a61e-cf59-72c2-b136-f54ba7df0c3b hit an unreachable outage; turn 01a2a622-6ac9-7442-97d8-a6eb7f9c3a35 finished; service available; outage ended: True |
| 9 | Explain one refusal from the terminal alone | pass | /cause on landing 01a2a616-1a95-73c9-9fe9-fab6a4c72300 |

Release 1 passes only when you record the pass.
