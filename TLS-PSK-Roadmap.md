# Linux Audit TLS PSK Roadmap

This roadmap breaks the TLS PSK work into implementation phases. The
requirements source is `tls-psk.md`. The roadmap does not replace those
requirements; it turns them into ordered work items that can be implemented,
reviewed, and tested incrementally.

The accepted TLS foundation commit is part of Phase 0, but Phase 0 is not
complete until the remaining policy, authorization, audit, documentation, and
test items in this document are finished.

## Roadmap Principles

- Keep the first supported TLS mode to TLS 1.3 with external PSK.
- Keep X.509 mutual TLS, replay windows, signed acknowledgements, durable ack
  ranges, and spool hash chains as later secure remote logging work.
- Make the collector listener authoritative for crypto policy. Sender
  configuration is a local expectation, not a way to weaken collector policy.
- Make configuration fail closed. Do not silently fall back from TLS to TCP,
  from `pqc` to classical key exchange, or from `system` to application-selected
  compatible behavior.
- Treat PSK identity as authorization state, not as a secret.
- Treat `tls_allowed_clients` as authorization state, not as key material and
  not as crypto policy.
- Prefer small, reviewable commits. Each phase can be split into multiple
  commits when the work items are independent.

## Phase 0: Complete The PSK TLS Shape  (COMPLETED)

Goal: make the TLS transport a viable PSK-based prototype with the final
configuration shape, identity authorization, fail-closed profile selection,
audit-system connection records, and clear operational limits.

Classification: technical requirement. The documentation and error-message
work in this phase also improves operator experience, but the primary purpose
is to establish the security model.

### 0.1 Add Explicit Authentication And Profile Options

Requirements:

- `tls-psk.md` `Core TLS Requirements`
- `tls-psk.md` `Configuration Surface`
- `tls-psk.md` `Crypto Profiles`

Implementation guidance:

- Add `tls_auth = psk` to auditd.conf and `audisp-remote.conf`.
- For this phase, accept only `psk` as the supported TLS auth mode. If
  certificate code remains in the tree, document it as outside the supported
  PSK path and reject ambiguous PSK plus certificate configurations.
- Add `tls_crypto_profile = compatible | system | pqc` to auditd.conf and
  `audisp-remote.conf`.
- Make `compatible` the default profile.
- Map interoperable TLS 1.3 PSK behavior with PQC hybrid plus classical
  fallback to `compatible`.
- Map system-controlled cipher and group selection to `system`. This profile
  defers to OpenSSL and the host crypto policy; it does not enable, verify, or
  certify FIPS mode by itself. FIPS deployments should configure the host for
  FIPS mode and use `system`.
- Map current PQC-required behavior to `pqc`.
- Allow `tls_require_pqc = yes` only as a temporary compatibility alias for
  `tls_crypto_profile = pqc`. New documentation should lead with profiles.
- Keep raw ciphersuite and group options as advanced overrides. Overrides must
  be checked against the selected profile floor.

Acceptance tests:

- Parser accepts `tls_auth = psk`.
- Parser rejects unknown `tls_auth` values.
- Parser accepts `tls_crypto_profile = compatible`, `system`, and `pqc`.
- Parser rejects unknown profile names.
- Missing profile selects `compatible`.
- `pqc` profile fails when a classical-only group is negotiated.
- `system` profile leaves cipher and group selection to OpenSSL/system crypto
  policy and fails closed if that policy rejects the TLS context.
- A TLS config error does not fall back to TCP.

### 0.2 Make PSK Identity Mandatory And Validated

Requirements:

- `tls-psk.md` `PSK Security Model`
- `tls-psk.md` `Configuration Surface`
- `tls-psk.md` `OpenSSL Implementation Mechanics`

Implementation guidance:

- Require `tls_psk_identity` whenever `transport = tls` and `tls_auth = psk`
  are configured on the sender.
- Require an expected PSK identity or `tls_allowed_clients` authorization on
  the collector (auditd).
- Remove the sender fallback identity `"audit-client"`.
- Validate identities at config load. Reject empty strings, strings above the
  configured maximum, NUL bytes, control characters, whitespace, and
  log-hostile characters.
- Keep the identity as an opaque printable label. It does not need to be a URI.
  Values such as `host-1234` are acceptable.
- Do not use the identity directly as a filesystem path. If a future store
  derives filenames from identities, encode or hash the identity first.

Acceptance tests:

- Sender PSK config without `tls_psk_identity` is rejected.
- Collector PSK config without identity authorization is rejected.
- Invalid identity strings are rejected at config load.
- No runtime path can silently substitute `"audit-client"`.
- Man pages and sample configs do not document `"audit-client"` as a default.

### 0.3 Add `tls_allowed_clients`

Requirements:

- `tls-psk.md` `PSK Security Model`
- `tls-psk.md` `Configuration Surface`

Implementation guidance:

- Add `tls_allowed_clients = /etc/audit/tls-psk-clients` to the collector
  configuration.
- Implement this file format:

```text
# identity   status    notes
host-1234    enabled   prod web host
host-5678    disabled  retired
```

- Ignore blank lines and `#` comments.
- Parse field 1 as the exact PSK identity.
- Parse field 2 as `enabled` or `disabled`.
- Treat all remaining fields as operator notes. Notes must not contain PSK
  material.
- Reject duplicate identities, invalid statuses, malformed lines, unsafe file
  permissions, and unsafe identity strings.
- Keep `tls_allowed_clients` as authorization only. It must not select crypto
  profile, ciphersuite, group, PSK file, or PSK material.
- If the collector still has only one `tls_psk_file`, allow at most one
  `enabled` identity and document that limitation.

Acceptance tests:

- Valid file with one enabled identity is accepted.
- Unknown status is rejected.
- Duplicate identity is rejected.
- Disabled identity cannot connect.
- Unknown identity cannot connect.
- File with unsafe ownership or writable permissions is rejected.
- Single-PSK mode rejects more than one enabled identity.

### 0.4 Authorize Before Event Ingestion

Requirements:

- `tls-psk.md` `Core TLS Requirements`
- `tls-psk.md` `OpenSSL Implementation Mechanics`

Implementation guidance:

- The server-side OpenSSL PSK callback receives a PSK identity from the client.
  The callback must check that identity against validated authorization state
  before returning usable PSK material to OpenSSL.
- Reject identities that are empty, malformed, unknown, disabled, or not
  compatible with the current single-PSK limitation.
- Store the accepted PSK identity in connection state after the handshake
  succeeds.
- Do not move the connection into normal audit record handling until the TLS
  handshake and identity authorization have both succeeded.
- Unknown identity failures should use stable failure reasons without leaking
  enough detail to make identity enumeration easy.

Acceptance tests:

- Authorized identity can complete TLS and send an audit record.
- Unknown identity fails before any audit record is ingested.
- Disabled identity fails before any audit record is ingested.
- A bad PSK for a known identity fails.
- Accepted connection state contains the established identity for later audit
  records and diagnostics.

### 0.5 Emit Audit-System TLS Connection Records

Requirements:

- `tls-psk.md` `OpenSSL Implementation Mechanics`
- `tls-psk.md` `References` entry for NIAP TLS package

Implementation guidance:

- Emit audit-system records, not only syslog or `audit_msg()` diagnostics, for
  TLS establishment success and failure.
- Include these fields when available:

```text
op=tls-accept
role=collector|sender
addr=<peer address>
port=<peer port>
id=<psk identity or ?>
profile=compatible|system|pqc
tls_version=TLSv1.3
cipher=<negotiated ciphersuite>
group=<negotiated group>
auth=psk
reason=<stable reason on failure>
res=success|failed
```

- Use stable reason strings. Suggested reasons include:
  `unknown-identity`, `disabled-identity`, `bad-psk`,
  `unsupported-profile`, `no-shared-cipher`, `no-shared-group`,
  `handshake-timeout`, and `openssl-error`.
- Never log PSK material, derived secrets, session secrets, or full key store
  dumps.
- Keep syslog diagnostics if useful, but do not treat syslog as satisfying the
  audit-system record requirement.

Acceptance tests:

- Successful collector-side TLS connection emits an audit record with peer,
  identity, profile, TLS version, cipher, group, auth mode, and result.
- Unknown identity failure emits an audit record with a stable reason.
- Disabled identity failure emits an audit record with a stable reason.
- PQC-required classical negotiation failure emits an audit record with a
  stable reason.
- Records do not contain PSK material.

### 0.6 Define Safe Reload Or Restart Semantics

Requirements:

- `tls-psk.md` `Configuration Surface`
- `tls-psk.md` `OpenSSL Implementation Mechanics`

Implementation guidance:

- Preferred behavior: reload `tls_allowed_clients` transactionally. Parse and
  validate the new file into temporary state, then atomically replace the
  active authorization table only after all checks pass.
- If transactional reload is not implemented in Phase 0, document that TLS
  authorization changes require restart and make sure reload cannot partially
  apply or discard working TLS authorization state.
- A malformed new authorization file must not remove the old working
  authorization table.
- A failed reload or restart validation must log a clear error.

Acceptance tests:

- Valid authorization reload replaces the active table.
- Invalid authorization reload preserves the old table.
- Active config is not partially updated on malformed input.
- Error logs identify the file and reason without exposing PSK material.

### 0.7 Document And Test The Phase 0 Contract

Requirements:

- `tls-psk.md` `Client Setup Process`
- `tls-psk.md` `Collector Enrollment Process`
- `tls-psk.md` `Additional Requirements To Levy`

Implementation guidance:

- Update auditd and `audisp-remote` man pages and sample configs for the Phase
  0 interface.
- Document that X.509 mutual TLS, the lifecycle utility, multi-key PSK store,
  replay windows, signed acknowledgements, and durable acknowledgement
  behavior are later work.
- Document single-PSK collector limitations if they remain.
- Keep OpenSSL raw options documented as advanced knobs only.

Acceptance tests:

- Config examples parse successfully.
- Tests cover missing identity, unknown profile, malformed
  `tls_allowed_clients`, disabled identity, PQC fail-closed behavior, and
  audit record fields.
- TLS-disabled builds reject `transport = tls`.

## Phase 1: Harden Crypto Profile Policy  (NOT STARTED)

Goal: replace scattered TLS policy decisions with data-driven profile
definitions that are easier to audit, test, and evolve.

Classification: technical requirement with user experience benefits. Operators
should select intent by profile instead of composing raw OpenSSL strings.

### 1.1 Implement Profile Definitions

Requirements:

- `tls-psk.md` `Crypto Profiles`
- `tls-psk.md` `Profile Construction Guidance`

Implementation guidance:

- Define profile data structures for `compatible`, `system`, and `pqc`.
- Each profile should declare TLS version, auth mode, minimum PSK length,
  ciphersuites, groups, disallowed features, whether system crypto policy owns
  cipher and group selection, and whether a PQC group is required.
- Build `SSL_CTX` objects from the selected profile rather than from scattered
  conditionals.
- Keep role-specific context setup in auditd or `audisp-remote`; keep
  role-neutral helper logic in the TLS helper library.

Acceptance tests:

- Each profile builds or fails with a profile-specific reason.
- `compatible` does not require PQC groups.
- `pqc` requires PQC or hybrid group negotiation.
- `system` defers cipher and group selection to OpenSSL/system crypto policy
  and fails closed when that policy rejects the TLS context.

### 1.2 Enforce Profile Floors For Overrides

Requirements:

- `tls-psk.md` `Configuration Surface`
- `tls-psk.md` `Crypto Profiles`

Implementation guidance:

- Treat raw ciphersuite and group settings as advanced overrides.
- Validate overrides after parsing and before creating the TLS context.
- Reject any override that weakens the selected profile below its floor.
- Log the selected profile and whether overrides were applied.

Acceptance tests:

- `pqc` with a classical-only override is rejected.
- `system` with a group or ciphersuite override fails closed when the platform
  policy rejects it.
- `compatible` accepts allowed classical groups.
- Unsupported OpenSSL group names fail with a clear error.

### 1.3 Define System Crypto Policy Interaction

Requirements:

- `tls-psk.md` `Crypto Profiles`
- `tls-psk.md` `Profile Construction Guidance`

Implementation guidance:

- Auditd defines requested security intent. OpenSSL and system crypto policy
  may narrow or reject that intent.
- If the intersection of auditd profile and system policy is empty, fail the
  TLS configuration.
- Do not silently lower `pqc` to classical behavior or replace `system` with
  application-selected `compatible` behavior.
- Add runtime checks where provider configuration can change behavior after
  configure time.

Acceptance tests:

- Simulated empty profile/policy intersection fails configuration.
- `pqc` cannot silently fall back to classical group.
- `system` cannot silently bypass a rejecting system crypto policy by using
  application-selected compatible behavior.

## Phase 2: Add Collector PSK Store Lookup

Goal: move from a single collector PSK to identity-based PSK lookup while
keeping `tls_allowed_clients` as the authorization list.

Classification: technical requirement. It enforces the per-sender PSK model.

### 2.1 Introduce `tls_psk_store`

Requirements:

- `tls-psk.md` `PSK Security Model`
- `tls-psk.md` `Configuration Surface`

Implementation guidance:

- Add `tls_psk_store = /etc/audit/psk.d` to the collector.
- The collector PSK callback should use the client-supplied identity to find
  the matching PSK store entry.
- The store must contain recoverable PSK secret material. A one-way hash alone
  is not enough for TLS.
- Do not derive unsafe pathnames directly from identity strings. Encode or hash
  identity-derived filenames.
- Keep `tls_allowed_clients` and `tls_psk_store` separate:
  authorization comes from `tls_allowed_clients`; secret lookup comes from
  `tls_psk_store`.

Acceptance tests:

- Two enabled identities can use different PSKs.
- A known allowed identity with missing PSK store entry fails.
- A known PSK store entry not present in `tls_allowed_clients` fails.
- Duplicate store entries are rejected.
- Unsafe store permissions are rejected.

### 2.2 Update The Server PSK Callback

Requirements:

- `tls-psk.md` `OpenSSL Implementation Mechanics`

Implementation guidance:

- Callback flow should be:

```text
identity from ClientHello
validate identity syntax
check identity is enabled in tls_allowed_clients
look up identity in tls_psk_store
load usable current PSK
give PSK session/result to OpenSSL
OpenSSL verifies binder
```

- Do not log enough detail to help attackers enumerate valid identities.
- Zeroize temporary PSK buffers after use.
- Preserve stable failure reasons for audit records.

Acceptance tests:

- Correct identity and PSK succeeds.
- Correct identity with wrong PSK fails.
- Unknown identity fails.
- Disabled identity fails.
- Failure records use stable reasons.

## Phase 3: Add Lifecycle-Ready Metadata

Goal: make the runtime files ready for a lifecycle utility without requiring
the utility to exist yet.

Classification: technical requirement with operational/user experience
benefits.

### 3.1 Define Versioned PSK Store Records

Requirements:

- `tls-psk.md` `PSK Security Model`
- `tls-psk.md` `Configuration Surface`

Implementation guidance:

- Define a versioned store record format.
- Each record should carry identity, secret, status, creation time, expiration
  time, owner or inventory reference, and optional non-secret fingerprint.
- Fingerprints are for inventory and diagnostics only. They must not replace
  the recoverable PSK secret needed by TLS.
- Metadata must not select crypto profile. The listener profile remains
  authoritative.

Acceptance tests:

- Valid metadata parses.
- Missing required fields are rejected.
- Unknown version is rejected or handled by a documented compatibility path.
- Metadata cannot override listener profile.

### 3.2 Parse Expiration And Status Without Over-Promising Behavior

Requirements:

- `tls-psk.md` `PSK Security Model`

Implementation guidance:

- Parse `enabled`, `disabled`, created, and expires fields.
- If expiration enforcement is not enabled yet, document that expiration is
  metadata only in this phase.
- Log clear warnings for expired records if enforcement is deferred.

Acceptance tests:

- Disabled records cannot connect.
- Expired records produce the documented behavior.
- Malformed timestamps are rejected.

## Phase 4: Reload, Rotation, And Revocation

Goal: make authorization and key changes safe during operation.

Classification: technical requirement and operational/user experience
enhancement.

### 4.1 Transactional State Replacement

Requirements:

- `tls-psk.md` `OpenSSL Implementation Mechanics`

Implementation guidance:

- Build new authorization and PSK store state in temporary objects.
- Validate all records before replacing active state.
- Atomically swap active pointers only after validation succeeds.
- Preserve the old working state on any parse, permission, crypto policy, or
  OpenSSL context failure.

Acceptance tests:

- Valid reload changes active authorization.
- Invalid reload preserves old authorization.
- Invalid PSK store preserves old key state.
- Reload failure emits a clear audit/syslog diagnostic without leaking secrets.

### 4.2 Planned Rotation

Requirements:

- `tls-psk.md` `PSK Security Model`
- `tls-psk.md` `Collector Enrollment Process`

Implementation guidance:

- Support either current/next PSKs for one identity or adjacent identities for
  planned rotation.
- Define when the sender switches to the new key.
- Define how long old keys are accepted.
- Avoid accepting a fleet-wide key during rotation.

Acceptance tests:

- Current key succeeds.
- Next key succeeds only in the documented overlap window.
- Retired key fails after rotation completes.
- Rotation state survives reload.

### 4.3 Revocation And Active Connections

Requirements:

- `tls-psk.md` `PSK Security Model`

Implementation guidance:

- Disabled identities must be blocked for new connections immediately after
  reload.
- Where feasible, close active connections for identities that become
  disabled.
- Emit audit-system records for revocation-triggered disconnects.

Acceptance tests:

- Disabled identity cannot reconnect after reload.
- Active connection for disabled identity is closed if active disconnect is
  implemented.
- Audit records show revocation reason without PSK material.

## Phase 5: Add Dedicated Lifecycle Utility

Goal: provide an operator-safe way to create, rotate, disable, list, and
validate PSK identities and secrets.

Classification: user experience enhancement backed by technical security
requirements. Manual file editing is too error-prone for release-quality PSK
lifecycle.

### 5.1 Utility Commands

Requirements:

- `tls-psk.md` `PSK Security Model`
- `tls-psk.md` `Collector Enrollment Process`

Implementation guidance:

- Provide commands for generate/enroll, list, show, rotate, disable, enable,
  retire, and validate.
- Generate PSKs using a cryptographically secure random source.
- On FIPS systems, use an approved generator through the active policy.
- Write files atomically with restrictive permissions.
- Update `tls_psk_store` and `tls_allowed_clients` consistently.
- Provide dry-run validation before modifying runtime files.

Acceptance tests:

- Generated PSKs meet length and randomness-source requirements.
- Files are created with safe ownership and permissions.
- Dry-run reports errors without modifying files.
- Disable prevents new connections.
- Rotate produces a valid transition state.

### 5.2 Operator Diagnostics

Requirements:

- `tls-psk.md` `Profile Construction Guidance`
- `tls-psk.md` `Client Setup Process`

Implementation guidance:

- Add a diagnostic command or mode that prints profile availability and why a
  profile is unavailable.
- Print identity status without printing PSK material.
- Print non-secret fingerprints for inventory matching.

Acceptance tests:

- Diagnostic output never includes PSK secret material.
- Unavailable `pqc` profiles and system-policy TLS rejections report actionable
  reasons.
- Disabled and expired identities are visible.

## Phase 6: Expand Test Coverage And Documentation

Goal: turn the implemented feature set into a reliable maintained interface.

Classification: technical requirement for release readiness.

### 6.1 Integration Tests

Requirements:

- `tls-psk.md` `Additional Requirements To Levy`

Implementation guidance:

- Add tests that run auditd and `audisp-remote` through the managed protocol
  over TLS.
- Cover success, unknown identity, disabled identity, bad PSK, malformed
  allowed-client file, permission failures, profile failures, reload failure,
  and slow handshake timeout.
- Test TLS-disabled builds reject TLS configuration.
- Test no automatic downgrade from TLS to TCP.

Acceptance tests:

- The integration suite fails if audit records are ingested before
  authorization.
- The suite fails if TLS config errors fall back to TCP.
- The suite fails if expected audit-system TLS records are missing.

### 6.2 Documentation Completeness

Requirements:

- `tls-psk.md` `Client Setup Process`
- `tls-psk.md` `Collector Enrollment Process`

Implementation guidance:

- Update man pages, sample configs, and admin guidance.
- Document enrollment, key generation, sender setup, collector setup, reload,
  rotation, disable, and troubleshooting.
- Keep unsupported future work clearly separated from supported PSK behavior.

Acceptance tests:

- Sample configs parse.
- Documented commands and paths match implementation.
- Troubleshooting guidance maps to actual stable failure reasons.

## Phase 7: Larger Secure Remote Logging Work

Goal: address security properties beyond the TLS transport.

Classification: future technical requirements. These are outside the PSK TLS
transport on-ramp.

Work items:

- X.509 mutual TLS with SAN, EKU, role validation, CA operations, revocation,
  renewal, and migration from PSK identities.
- Application-level sequence numbers and replay windows.
- Signed or MACed acknowledgements.
- Durable acknowledgement ranges.
- Gap records.
- Hash-chained spools.
- Cleartext TCP hardening controls that can disable legacy remote TCP.
- Larger `audisp-remote` role split if needed for durable secure forwarding.

Acceptance testing:

- Define these tests when the protocol design is written. Do not mix these
  requirements into the PSK transport acceptance tests except where the TLS
  code must avoid blocking future protocol work.
