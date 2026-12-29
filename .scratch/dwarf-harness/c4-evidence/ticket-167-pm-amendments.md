# Ticket 167: the project manager's amendments to the ruling

1. **S1** starts only from `.s` files the build could assemble, follows their includes and leaves the module cache out (the ruling accepts this).
2. **S2 is built in two halves** beside each other: S2a, the format (`contract/ledger`, `docs/CONTRACTS.md`), and S2b, the native part (`winexec`, and the `gitprocess` seam if needed). One joint review; the PM freezes F4-167 as D221 before S3 reaches `main`.
3. **Draft version.** Ticket 168 takes 6. This ticket takes the next one free when S3 lands.
4. **The owner's table** (brief section 6 with the ruling's section 10) goes to him from S4, and in short in the PM's next report.

## For S4 (2026-12-29)

5. **The policy notice once per window,** not at every landing: before the first request to check anything in this window, in two short lines. Every result then says where its tests ran, so nothing is lost. The upgrade notice stays as built. Suggested words, to be kept true: `Your tests run in an offline sandbox. Go builds still run under your account.` and `A test that needs the network, another program or files outside the project can stop a landing.` with `Type /help land` or the README's place for more.
6. **Where tests ran** is part of the result's own line or directly under it, never a separate message per check when all checks ran the same way: one line for the run, exceptions by check name.
7. **Plain timeline (168):** the same words, from the record; one entry per landing as 168 built it.
