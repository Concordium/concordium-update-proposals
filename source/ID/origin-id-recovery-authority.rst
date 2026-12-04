.. _origin_id_recovery_authority:

===============================================
Origin-ID Native Recovery Authority (Draft RFC)
===============================================

About
=====

This draft specification proposes an opt-in, pre-enrolled **recovery-only native
account authority** on Concordium. It enables an account owner who onboarded via
an approved origin identity (such as an EUDI PID, Google Wallet mDL, or standard
Concordium identity) to replace lost signing credentials on the **same account**
--- including credential index ``0`` --- without relying on a seed phrase and
without granting general spending authority to any recovery operator.

Status of This Document
=======================

This is an exploratory draft RFC submitted for Concordium protocol and identity
review. It does not activate any protocol update and leaves all existing
accounts and transaction validation rules unchanged unless explicitly adopted in
a future protocol update.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in :rfc:`2119`.

Motivation and Current Protocol Constraints
===========================================

Current Concordium credential-management rules enforce two important invariants
that prevent seedless total-loss same-account recovery on the existing protocol:

1. **Credential index 0 cannot be removed**: ``UpdateCredentials`` rejects
   removing the initial credential (index ``0``) with ``RemoveFirstCredential``.
2. **Key rotation requires the credential being rotated to sign**:
   ``UpdateCredentialKeys`` requires a valid signature from the credential whose
   keys are being replaced and rejects unsigned replacement attempts with
   ``CredentialHolderDidNotSign``.
3. **Ordinary multi-credential signers have general spending power**: Enrolling
   a recovery service as an ordinary account credential with threshold ``1``
   permits that service to sign arbitrary CCD/PLT transfers and smart-contract
   invocations directly, violating least privilege.

Consequently, when a user loses every enrolled device and has no surviving seed
phrase or retained local backup factor, no current protocol transaction can
replace lost signing keys on the original account while preserving the account
address, balances, and on-chain token ownership (for example CIS-8004 agent
registrations).

Design Goals
============

- **Same-account continuity**: Preserve the original account address, balances,
  identity-disclosure history, and on-chain ownership.
- **Least-privilege native enforcement**: A recovery authority MUST directly
  authorize only the explicitly specified credential/key replacement operation and
  MUST NOT directly authorize CCD/PLT transfers, smart-contract calls, or
  recovery-policy mutations.
- **Zero on-chain PII**: Same-person continuity records, issuer references, and
  origin-wallet presentations MUST remain off-chain.
- **Explicit owner opt-in**: Legacy accounts and accounts that do not enroll a
  recovery policy MUST remain unaffected.
- **Clear separation of capabilities**: Account signing authority and identity
  zero-knowledge proof readiness MUST be tracked and reported independently.

Proposed On-Chain Account State
===============================

An account owner (while holding active ordinary signing authority) MAY enroll or
update an optional ``RecoveryPolicy`` stored in account state:

.. code-block:: text

   RecoveryPolicy {
       policy_epoch: u64,                 // Monotonically increasing epoch
       authorizer_keys: Map<u8, VerifyKey>,
       threshold: u8,                     // 1 <= threshold <= len(authorizer_keys)
       allowed_actions: RecoveryActionMask, // Bitmask: REPLACE_CREDENTIAL_KEYS | ATTACH_CREDENTIAL
       timelock_seconds: u64,             // Optional delay before execution finalizes
       disabled: bool,                    // Owner-controlled kill switch
       recovery_nonce: u64,               // Monotonic anti-replay nonce
   }

Enrolling, modifying, or disabling ``RecoveryPolicy`` MUST require ordinary
account-threshold authorization from the account owner. Recovery authorizer keys
MUST NOT be permitted to modify ``RecoveryPolicy``.

Authorized Recovery Operations
==============================

When a valid ``RecoveryPolicy`` is active (``disabled == false``), a sufficient
threshold of ``authorizer_keys`` MAY submit a ``RecoverAccountKeys`` transaction
bound to:

- ``genesis_hash`` (chain binding)
- ``account_address`` (exact target account)
- ``expected_policy_epoch`` and ``expected_recovery_nonce`` (concurrency and
  replay protection)
- ``target_credential_index`` (explicitly permitting index ``0``)
- ``replacement_public_keys`` and ``replacement_threshold`` (new device keys
  with proof of possession over the recovery digest)
- ``expected_account_state_digest`` (prevents racing against concurrent device
  additions or policy updates)

Execution Rules
---------------

1. **Pre-activation rejection**: Nodes running protocol versions prior to
   activation MUST reject ``RecoverAccountKeys`` deterministically.
2. **Non-spending invariant**: Signatures produced by ``authorizer_keys`` MUST
   be rejected for every other transaction type (transfers, PLT operations,
   contract updates, baker/delegation configuration, and policy updates).
3. **Index-0 replacement**: When ``target_credential_index == 0``, the protocol
   replaces the signing keys and key threshold of credential index ``0`` in
   place, preserving the credential registration ID, account address, and
   anonymity-revocation commitments while immediately revoking every old key on
   that credential.
4. **Nonce and state advancement**: On execution, ``recovery_nonce`` MUST
   increment atomically. Any concurrent recovery transaction referencing the
   stale nonce or stale account-state digest MUST fail.
5. **Timelock and cancellation**: If ``timelock_seconds > 0``, the replacement
   enters a pending state during which the original account owner (using
   ordinary signing keys) MAY cancel the recovery and disable or rotate
   ``RecoveryPolicy``.

Off-Chain Continuity and Private Discovery
==========================================

On-chain consensus validates only cryptographic signatures from the enrolled
``authorizer_keys`` and the new device's proof of possession. Off-chain
continuity verification follows three rules:

- **Private enrollment handle**: At onboarding, the approved issuer or
  continuity service binds a random recovery-scoped handle to the enrolled
  person off-chain. Document numbers, name/DOB hashes, or general age proofs
  MUST NOT be used as continuity guarantees.
- **Multi-party authorization**: Production deployments SHOULD separate
  same-person continuity verification from independent recovery approval across
  distinctly keyed authorizers (``threshold >= 2``).
- **Identity-proof readiness**: Replacing account signing keys restores
  transaction signing immediately, but producing new Concordium identity
  zero-knowledge proofs on the replacement device still requires compatible
  identity-object material obtained through the approved issuer channel. Clients
  MUST surface restricted proof-readiness truthfully until identity material is
  restored or reissued.

Dependent Grant Invalidation
============================

Because same-account recovery preserves both the account address and on-chain
registry ownership (for example CIS-8004 Agent IDs), off-chain delegated grants
and agent consent relays SHOULD bind to an **account-authority fingerprint**
computed as a domain-separated SHA-256 digest over ``(genesis_hash,
account_address, account_threshold, sorted(credential_index, cred_id,
credential_threshold, sorted(key_index, verify_key)))``. Any credential key
replacement changes this fingerprint and forces explicit owner reauthorization
of dependent delegated grants.

Security Considerations and Residual Risk
=========================================

- **Authorizer quorum compromise**: Although ``authorizer_keys`` cannot sign
  transfers directly, a malicious or compromised threshold quorum could replace
  the owner's signing keys and subsequently spend funds indirectly. Mitigations
  include ``threshold >= 2`` across independent operators, non-zero
  ``timelock_seconds`` with owner cancellation, and out-of-band notifications.
- **Fees and sponsorship**: Unlike initial credential deployment, recovery
  transactions consume chain verification resources and MUST specify a valid
  payer (account balance or P10 sponsored transaction payer) with bounded energy
  cost.
- **Issuer exit**: Owners SHOULD be able to update or disable
  ``RecoveryPolicy`` while holding active keys so an account is never locked to
  a retired continuity provider.

Conformance and Test Vectors
============================

Any future protocol implementation referencing this RFC MUST include
cross-implementation test vectors covering:

1. **Legacy account invariance**: Accounts without ``RecoveryPolicy`` reject
   ``RecoverAccountKeys``.
2. **Pre-activation rejection**: Transactions submitted before protocol
   activation fail cleanly.
3. **Index-0 key replacement**: Sufficient authorizer quorum + target device
   proof of possession replaces index-0 keys; old device signatures fail
   immediately; new device signatures succeed.
4. **Non-spending enforcement**: Recovery authorizer keys attempting direct CCD
   transfer, contract call, or ``RecoveryPolicy`` update fail.
5. **Replay and concurrency rejection**: Reusing a consumed ``recovery_nonce``
   or submitting against a stale ``expected_account_state_digest`` fails.
6. **Timelock cancellation**: Active owner cancels a pending recovery within
   ``timelock_seconds``.
