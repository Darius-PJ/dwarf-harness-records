# Ticket 161: the project manager's amendments to the ruling

1. **Link addresses are shown (S3, `text.go`; replaces the known limit in section 12).** After the text of an `a` element with an `href`, the extractor writes the target in round brackets: absolute, resolved against the page's final address, `http` and `https` only, fragment dropped, at most 2048 bytes. It writes nothing when the target is the page itself, cannot be parsed, or is the same as the link's text. `Text` therefore also takes the page's final address: `Text(mediaType string, body []byte, base *url.URL) (string, error)`; `<base href>` is not read.
   - Reason: comparable harnesses show links, and until ticket 162 an agent has no other way to find the next page. It changes no authority: following a link is a new call through the same site test, and the address is page text, untrusted like the rest.
   - `TestWebText` gains one link in its fixture. No new test.
   - The description's sentence stays as ruled.
2. **D196:** the project manager reads the target-less start of `web.read` as the ruling does. It is a newly defined value of an open token, and no codec accepts different bytes.
3. **Go floor:** `golang.org/x/net` v0.60.0's own `.mod` states `go 1.26.0` (read by DesignerT161 from the module proxy).

4. **The agent is told its listed sites (S3).** After the ruled description: ` Websites listed for this agent: ORIGIN, ORIGIN.`, canonical, in byte order, with the 1,024-byte bound and the ending of `offeredDescription`; with all public sites held, the ruled sentence first, then the exact sites. Reason: without it an agent can only guess and collects refusals. They are the owner's own input.
