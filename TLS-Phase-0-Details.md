# PQC TLS PR Phase 0 Plans

This is a detailed Phase 0 review of the current `pqc` branch against the updated PSK TLS requirements [See Audit-Documentation/Remote Logging Requirements](https://github.com/linux-audit/audit-documentation/wiki/SPEC-Remote-Logging-TLS-Requirements). This also draws heavily from [NIAP's Functional Package for Transport Layer Security (TLS)](https://www.niap-ccevs.org/static_html/protection-profile/519/PKG_TLS_V2.1.html)

Phase 0 is the minimum bar for a viable prototype.
It does not require the future key lifecycle utility, full PSK store rotation, expiration enforcement, replay windows, durable ack ranges, or spool hash chains. It does require the PR to establish the right shape: TLS 1.3 PSK transport with explicit identity authorization, listener-owned crypto policy, audit-system connection records, and transactional reload of
authorization state.

## Summary

The `pqc` branch is a reasonable base. It already has TLS 1.3 PSK support on sender and collector, OpenSSL integration, PSK loading, TLS I/O wrappers, PQC group selection, and a nonblocking auditd handshake path.

The branch is not yet a Phase 0 prototype. The largest gaps are:

- no `tls_crypto_profile = standard | fips | pqc`;
- no explicit `tls_auth = psk`;
- PSK identity is optional and defaults to `audit-client`;
- collector-side identity authorization is missing;
- crypto connection establishment is not recorded as audit-system records with
  identity/result/reason;
- `tls_allowed_clients` and its transactional reload path do not exist;
- code still exposes raw PQC/cipher knobs as the primary policy surface;
- several coding-style and build-probe issues should be cleaned up before
  review.

## Phase 0 Required Changes

### 1. Add TLS Profiles

Current state:

- `src/auditd-config.h:99-107` and   `audisp/plugins/remote/remote-config.h:54-61` have raw TLS fields:
  `tls_cipher_suites`, `tls_key_exchange`, and `tls_require_pqc`.
- `src/auditd-listen.c:1358-1384` and `audisp/plugins/remote/audisp-remote.c:1188-1215` directly assemble cipher
  and group lists.
- The default group list is `X25519MLKEM768:X25519`, so the current default attempts PQC and then falls back to classical X25519.

Phase 0 target:

- Add `tls_crypto_profile = standard | fips | pqc`.
- Default to `standard`.
- Map current classical TLS 1.3 PSK behavior to `standard`.
- Map current `tls_require_pqc = yes` behavior to `pqc`, then deprecate or document `tls_require_pqc` as a temporary compatibility alias.
- Make `fips` either use OpenSSL/system crypto policy correctly or fail closed with a clear config error.
- Keep raw `tls_ciphersuites` and `tls_groups` as advanced overrides, not the normal documented policy surface.

Important policy point:

- The collector listener's profile is authoritative.
- `tls_allowed_clients` must not select or weaken crypto policy.
- If auditd is configured for `pqc`, clients that cannot negotiate PQC/hybrid key exchange fail closed.
- The sender's profile is only a local expectation and early-failure guardrail.

Suggested implementation shape:

- Add an enum for `standard`, `fips`, and `pqc` in both config structures.
- Add parser support in auditd and `audisp-remote`.
- Build a small profile table with:
  `name`, TLS version, ciphersuites, groups, minimum PSK length,
  requires FIPS policy, requires PQC group.
- For `standard`, use TLS 1.3 external PSK and strong classical groups.
- For `pqc`, use TLS 1.3 external PSK and require a negotiated PQC/hybrid
  group.
- For `fips`, fail closed until supported if the OpenSSL/system policy work is
  not part of this PR.

NIAP references:

- `FCS_TLSC_EXT.1.1` and `FCS_TLSS_EXT.1.1`: TLS client/server version
  support and rejection of old TLS/SSL versions.
- `FCS_TLSC_EXT.1.2` and `FCS_TLSS_EXT.1.2`: supported ciphersuites and
  preference order.
- `FCS_TLSC_EXT.1.3`: client-side rejection of deprecated, anonymous,
  export-grade, NULL, DES, 3DES, RC2, RC4, IDEA, MD5, and SHA-1 behavior where
  applicable.
- `FCS_TLSS_EXT.1.3`: server-side rejection when the client does not indicate
  at least one supported cryptographic parameter set.
- `FCS_TLSC_EXT.1.4`: ClientHello extension handling, including
  `pre_shared_key`, `psk_key_exchange_modes`, `psk_dhe_ke`, and no
  `early_data`.
- `FCS_TLSS_EXT.1.4`: server-side ClientHello extension processing.
- `FCS_TLSS_EXT.1.5`: server-side key establishment parameters.
- `FCS_TLSC_EXT.6.1`, `FCS_TLSC_EXT.6.2`,
  `FCS_TLSS_EXT.6.1`, and `FCS_TLSS_EXT.6.2`: relevant if TLS 1.3 resumption
  is later enabled; Phase 0 should avoid this by disabling ticket-based
  resumption and 0-RTT.

### 2. Add Explicit `tls_auth = psk`

Current state:

- PSK mode is inferred from `tls_psk_file`.
- Certificate mode is also implemented in this PR, although X.509 mTLS is now
  future work in the updated requirements.

Phase 0 target:

- Add `tls_auth = psk` as the first supported authentication mode.
- Require `tls_auth = psk` with `transport = tls` for this prototype, or make
  `psk` the default while documenting that X.509 is not part of Phase 0.
- Reject ambiguous configurations such as PSK and cert credentials together.
  The current sanity checks already reject PSK+cert combinations in
  `src/auditd-config.c:2190-2194` and
  `audisp/plugins/remote/remote-config.c:944-948`; keep that behavior.

### 3. Make PSK Identity Mandatory

Current state:

- Sender: if `tls_psk_identity` is missing,
  `audisp/plugins/remote/audisp-remote.c:1230-1237` silently uses
  `"audit-client"`.
- Collector: `src/auditd-listen.c:1300-1321` validates the identity only if
  `expected_psk_identity` is configured. If not configured, any identity that
  proves possession of the configured PSK can complete the handshake.
- Auditd config sanity checks require a PSK file or cert pair, but do not
  require `tls_psk_identity` for PSK mode
  (`src/auditd-config.c:2177-2209`).
- `audisp-remote` sanity checks also do not require `tls_psk_identity`
  (`audisp/plugins/remote/remote-config.c:931-960`).

Phase 0 target:

- Sender PSK mode must require `tls_psk_identity`.
- Collector PSK mode must require identity authorization through
  `tls_allowed_clients`.
- Remove the `"audit-client"` default for secure PSK mode.
- Reject overlong identities instead of truncating them.
- Validate identity strings at config load:
  nonempty, bounded length, printable ASCII, no control characters, no
  whitespace for the proposed whitespace-separated allowed-client file.

Recommended identity rules:

The identity is an opaque TLS 1.3 PSK identity, not a secret and not a required URI format. It should be stable, unique within the collector's authorization and PSK store scope, printable ASCII, bounded in length, and free of whitespace for the proposed file formats. Simple inventory-oriented values such as `host-1234`, `web-prod-17`, or `inventory-8f7a3c` are acceptable. A site can use a local namespace such as `collector-prod:host-1234` if it helps operations, but that is a local convention rather than an IETF or NIAP requirement.

The identity must not be used directly as a filesystem path.

NIAP references:

- `FCS_TLSC_EXT.1.5`: a TLS client may associate a PSK with a valid server
  identifier that matches a configured reference identifier.
- `FCS_TLSC_EXT.1.6`: the client must not establish the channel if the PSK
  associated with the server is invalid.
- `FCS_TLSS_EXT.2.4`: a TLS server may associate a PSK to a specific reference
  identifier. In this design, the configured PSK identity is that reference
  identifier.

### 4. Add `tls_allowed_clients`

Current state:

- No `tls_allowed_clients` option exists.
- The collector has a single `tls_psk_file` and optional single expected
  identity.
- There is no collector authorization list separate from PSK possession.

Phase 0 target:

- Add `tls_allowed_clients = /etc/audit/tls-psk-clients`.
- File format:

```text
# identity                              status    notes
host-1234                              enabled   prod web host
host-5678                              disabled  retired
```

- Blank lines and `#` comments are ignored.
- Field 1 is exact PSK identity.
- Field 2 is `enabled` or `disabled`.
- Remaining fields are notes and must not contain PSK material.
- Duplicate identities, unknown statuses, malformed lines, and unsafe
  identities fail validation.
- The file should be root-owned and not group/world-writable.

Phase 0 can keep the existing single `tls_psk_file` limitation if that limitation is explicit. If the author keeps one PSK secret for the prototype, the safest Phase 0 behavior is to allow exactly one enabled identity in `tls_allowed_clients`. Supporting multiple enabled identities with one shared secret undermines the per-sender PSK model and should not be presented as release-ready.

Full per-identity PSK lookup through `tls_psk_store` can wait for Phase 1.

Implementation guidance:

- In TLS 1.3 external PSK, the client does not send the PSK secret. It sends a
  PSK identity in `ClientHello`.
- OpenSSL passes that identity to auditd's server-side PSK callback.
- auditd must use the identity to decide whether the sender is allowed and
  which local PSK bytes to give back to OpenSSL.
- OpenSSL then verifies the TLS binder using those local PSK bytes.

Phase 0 should make this flow explicit:

```text
identity = identity supplied to the OpenSSL server PSK callback

if identity is empty, malformed, unknown, or disabled:
    record failure reason
    fail the handshake

if using the Phase 0 single tls_psk_file prototype:
    if tls_allowed_clients has more than one enabled identity:
        fail configuration load
    psk = contents of tls_psk_file
else:
    psk = lookup identity in the future tls_psk_store

if psk lookup fails:
    record failure reason
    fail the handshake

create the SSL_SESSION or PSK result for OpenSSL using psk OpenSSL verifies the binder and finishes or rejects the handshake
```

This means `tls_allowed_clients` is not the key store. It is the authorization list. For Phase 0, the single `tls_psk_file` supplies the one allowed sender's PSK material. For the release design, a separate lifecycle-managed PSK store should map identity to key material.

Do not add raw key material to `tls_allowed_clients`. Also avoid making an arbitrary pathname in `tls_allowed_clients` the long-term interface. File paths couple authorization edits to key storage layout and create extra path validation problems. If a temporary Phase 0 escape hatch is needed, document it as prototype-only. The preferred long-term shape is:

```text
# /etc/audit/tls-psk-clients
# identity                              status    notes
host-1234                              enabled   prod web host
host-5678                              disabled  retired
```

with either an implementation-defined store path:

```text
/etc/audit/tls-psk-store/<encoded-or-hashed-identity>.psk
```

or a later key identifier managed by the lifecycle utility:

```text
# identity                              status    key-id              notes
host-1234                              enabled   key-host-1234-v3    prod
```

In both future forms, the lifecycle utility owns creation, rotation, disable, retirement, permissions, and atomic replacement of the key material. The PR only needs to be shaped so that the OpenSSL callback can evolve from "one
enabled identity maps to `tls_psk_file`" into "identity maps to a per-sender PSK store entry" without changing the TLS handshake model again.

NIAP reference:

- `FCS_TLSS_EXT.2.4`: the server-side PSK must be associated with a specific reference identifier. `tls_allowed_clients` is the auditd authorization mechanism for deciding which configured reference identifiers are allowed to connect.

### 5. Authorize Before Event Ingestion

Current state:

- TLS clients are not moved into normal record handling until the TLS handshake completes (`src/auditd-listen.c:988-1045`), which is good.
- But successful handshake does not mean an enabled sender identity was authorized unless `expected_psk_identity` was manually set.

Phase 0 target:

- The PSK callback must reject unknown or disabled identities.
- The normal client handler must only start after the selected PSK identity is authorized.
- Store the accepted identity in the client state so audit records and later diagnostics can include it.

NIAP reference:

- `FCS_TLSS_EXT.2.4`: the server must associate the PSK with the expected client reference identifier. For auditd, no application records should be accepted until that association and authorization have succeeded.

### 6. Add Audit-System Connection Records

Current state:

- Accepted TLS handshakes log to `audit_msg()` with peer address, cipher, and
  group (`src/auditd-listen.c:995-999`).
- Successful accept sends `AUDIT_DAEMON_ACCEPT`, but only with address, port,
  and `res=success` (`src/auditd-listen.c:1040-1044`).
- TLS handshake failure logs only through `audit_msg()`
  (`src/auditd-listen.c:1062-1064`).
- Several pre-TLS failures send generic `AUDIT_DAEMON_ACCEPT` events, but not
  with TLS identity/profile/cipher/group detail
  (`src/auditd-listen.c:1093-1127`, `src/auditd-listen.c:1171-1176`).

Phase 0 target:

- Record cryptographic connection establishment in the audit system, not only
  syslog/audit_msg diagnostics.
- Required fields:
  local role (`collector` or `sender`), remote IP address and port, PSK
  identity when safely known, result, failure reason, profile, TLS version,
  cipher, negotiated group when available, and whether PSK authentication was
  used.
- Failure reasons should be stable strings that tests and operators can rely
  on, such as `unknown-identity`, `disabled-identity`, `bad-psk`,
  `unsupported-profile`, `no-shared-cipher`, `no-shared-group`,
  `handshake-timeout`, or `openssl-error`.
- Do not log PSK material.
- Unknown identity failures should avoid making identity enumeration easy. Log
  enough for operators, but do not leak whether an attacker guessed a valid
  identity unless policy explicitly accepts that tradeoff.
- Accepted collector-side TLS sessions must also be audit-recorded. This goes
  beyond the minimum NIAP server-side failure audit, but is appropriate because
  this TLS channel carries audit traffic.

Suggested event shape:

```text
op=tls-accept addr=192.0.2.10 id=host-1234 \
profile=pqc tls_version=TLSv1.3 cipher=TLS_AES_256_GCM_SHA384 \
group=X25519MLKEM768 res=success
```

For failure:

```text
op=tls-accept addr=192.0.2.10 id=? profile=pqc reason=unknown-identity res=no
```

Use the existing audit event mechanism consistently; syslog-only messages do
not satisfy the requirement.

NIAP references:

- Table 2, `FCS_TLSS_EXT.1.10`: failure to establish a TLS server session is
  auditable, with reason for failure as additional audit content.
- Table 2, `FCS_TLSC_EXT.1.11`: failure to establish a TLS client session is
  auditable, with reason for failure as additional audit content.
- Table 2, `FCS_TLSC_EXT.1.13`: TLS client session establishment and
  termination can be audited with the non-TOE endpoint of the connection.
  auditd should apply the same endpoint discipline to collector-side success
  records even though NIAP's TLS server table only calls out failure.

### 7. Make `tls_allowed_clients` Reload Transactional

Current state:

- TLS config changes require restart.
- `src/auditd-listen.c:1768-1777` frees the new TLS config strings during
  reconfigure rather than applying them.

Phase 0 target:

- Full TLS context reload may remain a restart-only limitation for this PR.
- `tls_allowed_clients` should still have a transactional reload path:
  parse the new file into temporary state, validate all records, then atomically
  replace the active authorization list.
- On parse/validation failure, keep the previous working authorization list.
- Log the failure clearly.

This establishes the future lifecycle model without requiring the lifecycle
utility in this PR.

### 8. Add Phase 0 Tests

Current state:

- `audisp/plugins/remote/test-tls-helpers.c` tests helpers.
- `audisp/plugins/remote/test-tls.sh` is an OpenSSL CLI smoke test, but it is
  not integrated into `make check` in `audisp/plugins/remote/Makefile.am`.
- `test-tls.sh` says it verifies config parsing and PSK/key validation, but
  Test 4 only writes a config file and checks that the file exists
  (`audisp/plugins/remote/test-tls.sh:96-131`).

Phase 0 target:

- Add config parser tests for:
  missing `tls_psk_identity`, invalid identity, missing `tls_allowed_clients`,
  malformed allowed-client file, duplicate identity, disabled identity, and
  unknown profile.
- Add auditd/audisp integration or focused harness tests for:
  authorized identity success, unknown identity failure, disabled identity
  failure, PQC-required failure, FIPS fail-closed behavior when unsupported,
  and audit-system connection records.
- Assert NIAP-style audit behavior: TLS failure records include a stable reason
  and success/failure records identify the non-TOE endpoint and PSK identity
  when safely known.
- Either wire `test-tls.sh` into the test plan or describe it as manual.
