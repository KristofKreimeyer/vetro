# Tizen 4 / 5.5 root: a path around the Node 4.4 keygen block (design proposal, untested)

**Status: proposal only. Not implemented. Written for the GU55TU8079 (Tizen
5.5) compatibility gap and anyone else on Tizen 4 or 5.5. See "Hardware
finding" below: open question #3 (does sdbd accept external connections on
this OS generation at all) has an early negative data point on a real
GU55TU8079.**

## The blocker

`rooting/service/platform.js`'s `prepare()` needs an RSA keypair to sign the
`launch.sh` bundle the root agent trusts. It uses `crypto.generateKeyPairSync`,
added in Node 10.12. Tizen 4 and 5.5 run the web-service host on Node 4.4, which
has no key-generation API in `crypto` at all (`createSign`/`createVerify`/
`randomBytes`/`createHash` exist; `generateKeyPairSync` does not). `prepare()`
detects this and throws `platformUnsupported` once, by design — see the comment
at `rooting/service/platform.js:256-263`. This is the only reason root is listed
as "Not available" for Tizen 4 and 5.5 in the README compatibility table: nothing
else in the `sdb-archive` flow depends on the Node version.

The repo already solves an analogous problem: `rooting/service/
root-preflight-capture.js` exists specifically *because* `child_process.execFile`
terminates Tizen's web-service host, so read-only preflight probes (`dotnet
--list-runtimes`, `getcap`, `tar --help`) are instead run **on the TV's own
shell**, dispatched through the same SDB `appinstall tpk` injection the root
launch itself uses, with output captured over a loopback TCP socket the shell
script writes to via `/dev/tcp/127.0.0.1/<port>` (bash's built-in TCP device).

## The idea

Generate the RSA keypair the same way: on the TV's shell, not in the Node
process, using whichever key-generation tool is actually present there (`openssl
genrsa` / `genpkey` is the natural candidate), and capture the PEM back over the
existing loopback-capture mechanism. No change to the Node host's crypto use is
needed — `prepare()` just gets its `publicPem`/`privatePem` from the capture
instead of from `crypto.generateKeyPairSync`, and continues to use
`crypto.sign('RSA-SHA256', ...)` for the launch-bundle signature (Node 4.4's
`crypto.createSign('RSA-SHA256')` already supports that half; no keygen needed
there, just a private key to sign with).

This is possible, in this codebase, specifically because of a detail in
`relaunch()` (`rooting/service/platform.js`, `sdb-archive` path): the SDB client
(`launchClient`) is already connected **before** `prepare()` is called —
`sdb.connect(...)` resolves first, then the preflight probes, then `prepare()`
runs with that live client in scope. So `prepare()` could reuse
`root-preflight-capture.js`'s `createRunner(client, injection, opts)` to run the
keygen command on-device, exactly like the existing preflight checks do, before
writing the signed bundle to the staging directory.

## Sketch (not written as real code; needs on-device verification first)

```
// inside prepare(), only when crypto.generateKeyPairSync is unavailable:
var runner = createRunner(launchClient, buildInjection, {directory: '/home/owner/share/tmp'});
return runner('/usr/bin/openssl', ['genpkey', '-algorithm', 'RSA', '-pkeyopt', 'rsa_keygen_bits:2048'])
    .then(function (result) {
        if (!result.ok) throw platformUnsupportedOrPrepareFailed(result);
        var privatePem = result.output;
        return runner('/usr/bin/openssl', ['rsa', '-pubout'], {stdin: privatePem}) // needs stdin support, capture runner doesn't have it today
            .then(function (pub) { /* ...write staging files, sign with crypto.createSign using privatePem... */ });
    });
```

That last step is the first real gap: `createRunner`'s `run(file, args)` has no
way to pipe data to the shell script's stdin today (it only captures stdout via
the TCP callback). Feeding the private key into a second `openssl` call to
derive the public key needs that, or a single combined command
(`openssl genpkey ... | tee priv.pem | openssl rsa -pubout`) written as one
shell line instead of two `run()` calls. The existing `quote()`/command-join
logic in `root-preflight-capture.js` already builds arbitrary shell command
lines, so a combined one-liner is the more direct fit — no API change needed in
`createRunner` itself, just a differently composed command.

## What needs confirming on real hardware before anyone writes the real patch

1. **Does `/usr/bin/openssl` (or any key-generation tool) exist on Tizen 4/5.5,
   and does it support `genpkey`/`genrsa` for 2048-bit RSA?** Tizen's BusyBox
   images vary by version; this is unverified. If it's missing, the same
   SDB-injection approach could instead push a tiny precompiled keygen binary,
   but that's a materially bigger change (a new payload, like
   `payload/net6/`, and a new build/signing step).
2. **Does the sdb-archive launch path (`.NET`-based `SamsungTvArchiveRoot.dll` /
   `SamsungTvRootAgent.dll`) even run on Tizen 4/5.5's firmware?** The design
   above only unblocks *keypair generation*; the root agent payloads
   themselves are .NET binaries invoked via `dotnet`, and whether a usable
   .NET runtime is present on 2018–2020 Tizen firmware is a separate, unverified
   question. The Tizen 5.0 community port (Q80R, issue #35) used Node 16 and its
   own launcher/registry paths — not evidence either way for the stock Tizen
   5.5 firmware or for this specific blocker.
3. **Does the `sdbd` dev gate on these older firmwares accept `appinstall tpk`
   at all**, the same way the 1722.x firmware and some Tizen 6-9 sets refuse it
   (the existing `archiveGateRefused`/`tryVddebugFallback` fallback logic)?
   Unknown for Tizen 5.5.
4. **Signing without `crypto.sign`:** if for some reason that call itself turns
   out unavailable in this Node 4.4 build (unlikely — `createSign` is much
   older than `generateKeyPairSync` — but unconfirmed), the whole signature step
   would also need to move to the on-device shell (`openssl dgst -sha256 -sign`),
   which the same capture mechanism could run.

## Recommended next step

Before writing the real patch: get a diagnostic report from a Tizen 5.5 TV
(`Quick settings → Developer settings → Diagnostic report`) with Developer Mode
and the SDB local-network toggle on, and manually check from a PC on the LAN
whether `sdb shell which openssl` (or an equivalent one-off probe) succeeds, and
whether `.NET` is reachable at all on that firmware. Both are five-minute checks
that would confirm or rule out this design before any code is written against
it.

## Hardware finding (2026-12-13, GU55TU8079UXZG, firmware T-NKLDEUC-2743.0)

Tried against the device this doc was written for, from a PC with Developer
Mode's Host PC IP correctly matching the PC's real LAN address (confirmed with
`ipconfig getifaddr`), port open (`nc -zv` succeeds on both the native sdbd port
26101 and Vetro's own tunnel port 26201), and no "allow this computer" prompt
appearing on the TV: `sdb connect <tv-ip>:26101` and `:26201` both fail at the
protocol level with `error: failed to connect to remote target`, using the sdb
binary bundled with Tizen Studio 6.1.

This is not unique to this TV or this Vetro build: the identical error and
symptoms (TCP reachable, Developer Mode on, correct Host PC IP, reboot done,
still "failed to connect to remote target") are reported, unresolved, on
Samsung's own developer forum —
[one report](https://forum.developer.samsung.com/t/sdb-connect-error-failed-to-connect-to-remote-target-ip/40452)
got no working fix, only a redirect to Samsung's seller support channel, and a
[second report on a QN65QN90D](https://forum.developer.samsung.com/t/unable-to-connect-via-sdb-on-qn65qn90dafxza-with-developer-mode-enable/39639)
describes the same failure on a different, much newer model. That suggests the
cause is either a protocol-version mismatch between modern sdb clients and
certain sdbd builds, or a firmware/region-dependent restriction on SDB sideload
— not something specific to Tizen 5.5, and not something this one device rules
in or out on its own.

This doesn't invalidate the design above (the vddebugmenu and sdb-archive
backends elsewhere in this repo clearly do get a working SDB connection on
other TVs), but it does mean: **before writing the real patch, getting `sdb
connect` to work at all on a given Tizen 4/5.5 unit is its own unresolved
prerequisite**, separate from the keygen workaround. Worth trying on this
device next: an older sdb/Tizen-Studio release (closer in age to 2020-era
firmware) in case this is a protocol-version issue, and comparing against
`rooting/service/sdb.js`'s own handshake implementation (which this repo's
*existing* Tizen 6+ backends use successfully) to see whether it tolerates
something the standalone sdb client does not.

## Why this is a proposal, not a PR with code

The repository's own rooting documentation (`TIZEN10-ROOT.md`,
`app/docs/RELEASE-AUDIT.md`) is explicit that every backend here has been
validated against real hardware state transitions, with the exact firmware and
what was and wasn't observed. Landing an unverified keygen path that *looks*
like a fix but has never completed a real launch-command → agent-callback cycle
on Tizen 5.5 would misrepresent its status to every other Tizen 4/5.5 owner who
reads the compatibility table. This document exists so the idea and its open
questions are tracked, and so the actual implementation can start from a
verified "openssl exists, .NET exists, sdbd accepts appinstall" baseline instead
of guessing three things at once.
