# Amendment A1 to the ruling, section 7 (certificate checking)

**Candidate (d) is sound and replaces "system roots" on Windows, with the four changes below.** On macOS, https must be refused rather than only documented. I read your `verify.go` and `probe2.log` and the Go 1.27.5 sources, and ran nothing. Statements about Windows' or Apple's engines that I could not read are marked [INFERENCE].

## New text for section 7, "Request"

Replace "TLS 1.2 or later with system roots and the host as server name" with:

> TLS 1.2 or later, with the host as server name. Checking a certificate must never make the system contact an address that a certificate names.
> - **Linux and any system where Go verifies by itself:** system roots, unchanged.
> - **Windows:** the Windows engine chooses the trusted root with issuer fetching turned off; Go verifies the chain, name, usage and dates against that root alone.
> - **macOS and iOS:** an `https` hop is refused as `web_tls_failed` before its lookup, until that system has its own answer.

## Your questions

**1. Reach of `CERT_CHAIN_DISABLE_AIA`.**
- **Issuer fetches:** [INFERENCE] the flag covers only these. Your probe proves that part on this build.
- **Revocation addresses (CRL, OCSP):** [INFERENCE] the engine uses them only under a revocation flag, and none is set.
- **Trust lists:** a certificate cannot name one. The memory store holds certificates only, so a server cannot supply one. [INFERENCE] Windows' own lists come from Microsoft's address.
- **Cross-certificate distribution points (OID 1.3.6.1.4.1.311.10.9.1):** not covered by the flag. [INFERENCE] I believe the engine honours them only on certificates in machine stores, but I cannot establish that from here. So no sent certificate carrying that extension may reach Windows (change 2).
- **Why not flag 0x4 (cache-only retrieval):** [INFERENCE] it would also stop the root-list update, and sites whose root Windows has not fetched yet would fail.

**2. `ChainCount` above 1.** [INFERENCE] This arises only when trust comes through a trust list. The last chain then starts at the list's signer, which Go cannot verify. Your code would fail closed there in `Verify`. Make it explicit by refusing unless `ChainCount` is 1 (change 1). A non-self-signed last element is fine; Go accepts it as an anchor.

**3. Site literals.** Yes. `VerifyHostname` parses the name as an address first and then matches IP SANs only (`crypto/x509/verify.go:954-963`). The bare canonical IPv6 form works without brackets. `localhost` matches a DNS SAN.

**4. What `InsecureSkipVerify` turns off.** It turns off exactly one block (`crypto/tls/handshake_client.go:1193-1212`): chain building against the roots, at the current time, with the server name and server usage. Your `leaf.Verify` with `DNSName`, empty `KeyUsages` and zero `CurrentTime` puts all of it back. Everything else still runs:
- certificate parsing, the RSA size cap, the key-type check and the handshake signature;
- `VerifyConnection` itself, with the peer certificates already set (`:1235`, `:1245`), also on a resumption.

## Changes to (d), binding for S2b

1. **One chain only.** Refuse unless `ErrorStatus` is 0 and `ChainCount` is 1.
2. **Screen first.** Before any Windows call, refuse if a sent certificate carries extension 1.3.6.1.4.1.311.10.9.1.
3. **Name from `site.Host`**, captured as your closure does, never from the connection state. The state's server name is empty for an address.
4. **Default deny.** `VerifyConnection` returns nil only after `Verify` succeeds. Every Windows error refuses; there is no fallback to the stock check. `InsecureSkipVerify` appears only in the Windows file, in the same literal as `VerifyConnection`.

**Notes for the coder:**
- Free the leaf context on every path. The probe leaks it when a later certificate fails to add.
- `URLRetrievalTimeout` has no measured effect here. Leave it out, or keep it without a comment claiming a bound.
- Update `doc.go`.

**The x/sys import.** D151 requires a decision entry for a new importer. I approve `internal/core/webread` and its own tests as an importer (originator `assistant`, amends D151, D168 and D190, no module added). S2b then also edits `tools/check/boundary.go` and its test. The alternative is package `syscall` alone, as `crypto/x509/root_windows.go` does, which needs neither; your choice.

## macOS

Go never switches Apple's network fetch off; the calls are in `root_darwin.go:40-65`, and no such call exists in `internal/macos/security.go`. [INFERENCE] Under the SSL policy Apple fetches missing issuers by default. The switch cannot be reached without cgo (D28).

Documenting this is not enough, because the warning's sentence "This computer and the local network stay closed unless you list them" is exact and unconditional. So refuse `https` there before the lookup, in a file tagged `darwin || ios`. `http` and the loopback tests are unaffected. The README says https pages cannot be read on macOS yet.

## The one test (Windows only)

Your first case, as test 5a in section 10, for example `TestReadCertificateFetchesNothing`:
- **Leaf:** for `127.0.0.1`, signed by a CA that exists only in memory. Its issuer, OCSP and CRL addresses all point at a loopback listener, with a fresh random path each run because Windows caches fetches.
- **Call:** `Read` of `https://127.0.0.1:PORT/`.
- **Expect:** `web_tls_failed`; zero connections at the listener; zero requests at the server; `allow` called once.
- **Second row:** the same leaf with the cross-certificate extension, with the same expectations.

It fails if the flag, the screen or `VerifyConnection` is lost. A passing chain cannot be tested offline, so `probe2.log` goes into the evidence.

**One more probe row is needed.** Dial `go.dev:443` with host `example.org`; it must end in a name mismatch. `wrong.host.badssl.com` was a connection reset in both modes, so nothing yet shows the name check under (d). A `1.1.1.1` row is welcome if cheap.

## Remaining limits and owner items

- **Hold past 5 seconds:** [INFERENCE] Windows may still wait on Microsoft's server when it updates its own root list. The target is fixed and the wait is Windows' own.
- **Not applied:** [INFERENCE] the pinning rules of Windows' SSL policy, which concern configured pins.

**ownerGates:** none. To tell him:
- Sites that send an incomplete certificate chain are refused unless Windows already holds the missing certificate.
- Windows may contact Microsoft for its root list.
- https reading is off on macOS for now.

S1 to S4 are otherwise unchanged. For S2b, send me the diff, the plain and race logs of the new test, and the probe log with the added row.