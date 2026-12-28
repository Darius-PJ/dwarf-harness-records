# Ticket 163: the project manager's amendments to the ruling

1. **A twelfth cause, `folder_file_absent`** (section 5): reading a file that doesn't exist, or listing a subfolder that doesn't. Tool outcome `unavailable`. Terminal text: `There is no file "FILE" in F.` A change that expects an existing file stays `folder_conflict`.
2. **Permissions** (section 7): a replace compares the old file's permissions with the temporary file's. A delete is refused with `folder_file_special` when the file's permission list is protected or holds an explicit entry. A rename makes no permission check, because the file keeps its own.
3. **The protected places come from the caller** (sections 7 and 12): colony, program, the three AppData folders and the registered repositories' common directories. An empty colony, program or AppData list refuses. Core takes the real list from the host; tests pass made-up folders.
4. **Cloud folders at the give** (section 7, rule 4 of "What can be given"): the Microsoft cloud tags are allowed at a give as they are in a call, and offline or online-only folders are refused.
5. **A registered repository whose directory no longer exists** doesn't count as a protected place that can't be established (rule 8). Any other failure still refuses.
6. **A file that changes size while it is read** is `folder_in_use`.
