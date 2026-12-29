# Ticket 165: the project manager's amendments to the ruling

1. **Order.** Ticket 164's network slice waits for the owner, so nothing here waits for it: 162 S3, then 165 S3; 162 S4, then 165 S4. S1 and S2 start on the integration base that holds 162's S1 and S2.
2. The freeze of F3-165 is D215, recorded when S1 lands. Nothing of this ticket reaches `main` before ticket 161's Core and owner commands have.
3. Ticket 165's tracker entry names 161 as a blocker. Its Core and owner commands are approved; only the reading of HTML waits for the owner. Building starts, closing waits for 161.
4. The owner has not been asked for real-service checks. None is made.

- **From S2b, stated here so that it is not lost:** a session identifier shorter than 16 characters is exempt from the reflection check (it would match ordinary text). Such an identifier can therefore appear in a stored or disclosed answer; no document may claim that session identifiers never do. The 2 MiB limit is for one catalogue, not for the process: past pins and start validation grow with the number of recorded catalogues.
