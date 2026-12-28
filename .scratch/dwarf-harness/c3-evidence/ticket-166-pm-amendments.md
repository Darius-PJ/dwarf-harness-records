# Ticket 166: the project manager's amendments to the ruling

1. **The owner's message during a list turn (S3; ruling P9 and its message row).** Core's part stands: the message is refused busy with `continuing_turn_active`, and the hold keeps the next list turn from starting. The terminal does not ask him to type it again. The window keeps that one refused message and sends it once, as a new command, when the turn's ending arrives. The refusal was definite, so this is no retry of an unknown outcome.
   - Text on refusal: `<A> is in the middle of a turn. Your message for <C> goes next, before any other list turn; this window sends it when the turn ends. /continue stop <A> stops the turn now.`
   - A second message for the same agent meanwhile is not kept, and the window says so. A lost connection, a closed window or `/continue stop` drops the kept message, and the window says so where it still can. After that the ruling's own rows apply: the hold lasts until his next message, `resume`, `off`, `stop` or a restart.
   - Reason: the ticket says that a message from the owner is taken before the next task.
