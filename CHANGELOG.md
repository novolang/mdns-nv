# Changelog

All notable changes to mdns-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.0 — 2026-11-03

### Changed

- **The oracle case that joins the multicast group is named for what
  it does.**  `mdnsbrowse_tests.nv`'s
  `test_the_multicast_group_cannot_be_joined_on_this_toolchain` is now
  `test_a_socket_joins_the_multicast_group_on_this_toolchain`.  Its
  assertions are unchanged; on this toolchain `mdnssock.open` takes the
  224.0.0.251 membership and the case's live branch runs.

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-13

The **implementation**.  Every body under `src/` lands, both oracle
suites run green without sleeping, and the package is a working mDNS
responder and querier.  Version 0.0.3 is the interface this release
implements; no signature and no effect row changed except the one
addition below.

### Added

- The bodies of all eight modules: `mdnsfault`'s eleven messages,
  `mdnstime`'s arithmetic, `mdnsrec`'s reading of the class field and
  goodbyes, `mdnssd`'s names and records, `mdnsclaim`'s
  probe-announce-conflict-rename pump, `mdnsquery`'s cache and
  known-answer suppression, `mdnsresp`'s plan-and-suppress responder,
  and `mdnssock`'s socket, group and clock.
- `mdnsrec.type_of` — the type a record carries as the enum rather than
  as a number.  § 8.2's tiebreak compares class, then type, then rdata,
  and a caller doing that comparison at the record level needs a wire
  number that only the `data` variant can reach.  The interface published
  `canonical_rdata` and `default_ttl` and had no way to ask for the type
  itself, which is the gap this closes.
- `tests/mdns_edge_tests.nv` — 37 tests over the four properties a
  reader cannot get wrong (a pointer into the middle of a name and a
  pointer chain that is refused, a name compared case-insensitively and
  per label, the class field's top bit as two flags, and a TTL of zero
  as "delete this"), and over the lines the two oracle suites leave,
  including the socket surface through a socket the file builds itself.
- A device probe at `tests/embedded_probe.nv`, already present as the
  interface's claim, is now built and checked against the bodies: it
  runs twenty-four assertions over `mdnstime` and compiles for
  `--target=nrf52-qemu`.

### Changed

- `std.net` grew the four socket options this package was waiting for
  (`>= 0.20.2`): `udp_join_group`, `udp_set_multicast_ttl`,
  `udp_set_reuseport` and `udp_bind_on`.  `mdnssock.open` now joins
  224.0.0.251 instead of answering `MdnsFaultNoMulticastMembership`, and
  `join_group` is reachable and tested.  The header comment that said the
  standard library exposed none of them is corrected.
- `mdnsresp.split_response` builds each chunk's additionals through the
  private `extras_for` helper rather than carrying a variable that is
  emptied after the first push: the same behaviour, said once.
- `novo.toml`: `version = "0.1.0"`, `stability = "experimental"`,
  `novo = ">= 0.20.2"` (the version this release was verified against),
  and the description without the interface tail.
- README: the `NOT IMPLEMENTED` block and the implementation-status
  table are gone, and the sentences the bodies made false are corrected —
  the socket-option row landed, so "what is not included" now names what
  is actually absent (the interface-address list, the received packet's
  IP TTL, IPv6), and the device build command is the one that runs.
- The oracle suites' comments are corrected where the implementation
  made them false (the "RED ON PURPOSE" release stamps, and the socket
  test's case titles).  No assertion was touched.
- Seven lines under `src/` carry a `// cov: skip` marker, each with its
  reason: four in `mdnssock` (the kernel always formats `ADDRESS:PORT`
  for `udp_recv_from`, and an unopenable datagram socket needs an
  exhausted descriptor table), one in `mdnsrec` and one in `mdnssd`
  (every name dns-codec-nv can build renders to text it parses back, and
  `MDNS_SERVICE_ENUM` is a constant this package wrote), and one in
  `mdnsrec` (`is_probe` refuses an empty question list two lines above a
  `list.first` that cannot then miss).

### Known

- **`MdnsDatagram.ip_ttl` is always `-1`.**  `udp_recv_from` does not
  report the IP header's TTL, so the field the interface published is
  filled with "unknown" and not with a number.  § 11's check is therefore
  a caller's to make: `mdnsquery.accept_response` takes the TTL as an
  argument, and `-1` means accept, because refusing every packet on a
  platform that cannot report it is worse than not checking.
- **`mdnssock.interface_addresses` answers `MdnsFaultTransport`.**  No
  call in `std.net` lists an interface's addresses, and shelling out to
  `ip -4 addr` would need `[io]` and a child process.  A caller reads the
  address from the platform and passes it to `open`.
- **One oracle test keeps a name its body no longer agrees with.**
  `mdnsbrowse_tests.nv`'s
  `test_the_multicast_group_cannot_be_joined_on_this_toolchain` asserts
  what the socket surface does, and on this toolchain the group now
  joins.  The comments inside the test say what the socket surface
  does; the name is corrected in the next release (see above).
- **`std.net` reports no IPv6 datagram socket**, so the `ff02::fb` group
  is out of reach; the package is RFC 6762's IPv4 half.

## 0.0.4 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.3 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- dns-codec-nv: `^0.0.1` to `^0.1.0`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-12

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `mdnsfault` — the faults, `[]` throughout.  A conflict is NOT in the
  enum: renaming is a state transition and not an error, and what is
  here is the case where fifteen renames did not help.
- `mdnstime` — every timing rule as integer arithmetic and the two bits
  RFC 6762 steals from the class field, `[]` throughout and
  `@tier(embedded)` on all of it.  The module names nothing else in the
  world, on purpose: it is the one this package's device probe can be
  built against.
- `mdnsrec` — dns-codec-nv's records read the way mDNS means them, `[]`
  throughout: the cache-flush bit and the unicast-response bit are the
  SAME bit with two meanings and get two pairs of functions, a goodbye
  is a TTL of zero, and a legacy query gets a different answer entirely.
- `mdnssd` — RFC 6763's names and the four records of a service, `[]`
  throughout: an instance name is a human-readable label and is never
  escaped, a TXT key with no value is not a key with an empty value,
  and PTR SRV TXT and A go in one packet because that is the difference
  between a list that appears and one that fills in.
- `mdnsclaim` — probing, announcing and conflict resolution, `[]`
  throughout with the clock an argument: `MdnsClaimWait(at_ms)` as the
  load-bearing variant, and the tiebreak as a lexicographic comparison
  over wire bytes rather than a first-come rule that cannot converge.
- `mdnsquery` — the cache and known-answer suppression, `[]`
  throughout: a bounded cache because anybody on the link can fill it,
  four refreshes rather than one, and the half-life rule that keeps a
  querier from suppressing the response that would have refreshed it.
- `mdnsresp` — answering and the four reasons not to, `[]` throughout:
  a plan rather than a message, `suppress` for the answer somebody else
  gave first, and unique against shared deciding the timing.
- `mdnssock` — the host half: `[net]` for the socket and the group,
  `[time]` for the ONE clock read in the package.
- `tests/embedded_probe.nv` — twenty-four checks over `mdnstime`, built
  for `--target=nrf52-qemu` by hand, because the audit's
  `core-embedded` row belongs to `core` packages and this one is `host`.
- API tests in `tests/mdnsclaim_tests.nv` and
  `tests/mdnsbrowse_tests.nv`, neither of which sleeps.  Red until the
  bodies land.

### Named as missing

**Multicast group membership, which this package cannot work without.**
`std.net`'s datagram surface has no socket-option call of any kind, so
there is no `IP_ADD_MEMBERSHIP`, no `IP_MULTICAST_TTL` of 255, no
`SO_REUSEPORT` on port 5353 and no bind to one interface address.
Without the first of those a responder receives nothing at all.  Also
named: UDP answering `Bytes` rather than a NUL-terminated `Str` (ntp-nv
named the same row), an IPv6 datagram socket, and a way to read a
received packet's IP TTL.

**`mdns-core-nv`**, which the README recommends taking: the commonest
mDNS responder in the world is a device, and a device cannot depend on a
package that names `std.net` anywhere in its assembly.

### Design notes

**Seven of the eight modules declare no effects, and the split is
arranged so they can move.** Only `mdnssock` needs the network and the
clock; it depends on the other seven and nothing depends on it. An
`mdns-core-nv` would be `mdnsfault`, `mdnstime`, `mdnsrec`, `mdnssd`,
`mdnsclaim`, `mdnsquery` and `mdnsresp` unchanged, leaving `mdnssock`
here. The consumer for it is a device, which cannot depend on a package
that names `std.net` anywhere in its assembly. Only `mdnstime` can carry
the embedded tier as things stand, because the other six name
dns-codec-nv's types and a probe cannot be built against a dependency's
sources on this toolchain.

**`[rand]` was not taken.** mDNS needs three random draws: the delay
before the first probe, the deferral on a shared answer, and the jitter
on a cache refresh. All three are arguments — `jitter_ms`, `draw`,
`jitter_percent` — so the declared effects stay `[net, time]` and every
schedule is reproducible in a test. ntp-nv made the same choice for its
nonce and tls-nv for its handshake randomness.

**`[time]` is one function and it is monotonic.** That is a different
clock from the civil-time reads tls-nv and s3-nv make.

**Three things changed against the reference implementations**, which
are the `mdns` Rust crate for browsing and Avahi for responding. Both
own a thread and a socket and hand the caller a stream of events; here
`poll` answers a step and an instant instead. Avahi treats the class
field as a class and special-cases the cache-flush bit at each of the
half-dozen places it matters; here the bit is split off once, in
`mdnsrec`. Both hide the probe; here `mdnsclaim` is a public state
machine with a public tiebreak function, because "did this name get
claimed, and against whom" is the question an operator asks when two
devices are fighting.
