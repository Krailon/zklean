# zklean

**Prove that you have a proof, without revealing the proof itself.**

`zklean` is a proposed Rust-based toolkit for generating and verifying zero-knowledge certificates of Lean 4 theorem proofs. Its goal is to let a researcher publicly demonstrate possession of a valid formal proof of an independently specified mathematical statement while keeping the proof terms, intermediate lemmas, and proof techniques private.

The initial approach combines an independent Lean kernel ([Nanoda](https://github.com/ammkrn/nanoda_lib)) with the [RISC Zero zkVM](https://github.com/risc0/risc0) and security checks inspired by the [Lean Comparator](https://github.com/leanprover/comparator).

> **Status: pre-alpha / design stage.** This README describes the intended system, not an implemented or audited release. The CLI, crate layout, certificate format, and examples of command execution below are proposals. Nanoda's zkVM compatibility, receipt privacy configuration, and performance have yet to be established. Do not use this project to certify real discoveries until its security properties have been validated.

## Motivation

AI-assisted theorem proving is making it increasingly possible to discover formal mathematical proofs before researchers have had time to understand, simplify, or explain them. This creates a tension between establishing priority and producing a useful mathematical publication.

A timestamped hash can establish a commitment to an undisclosed artifact, but cannot demonstrate that the artifact is a valid proof. A public Lean proof allows independent verification but reveals the underlying mathematics.

`zklean` aims to provide a third option:

1. Privately obtain a formal Lean proof of a public theorem.
2. Generate a publicly verifiable zero-knowledge certificate of successful proof checking, bound to that theorem and a commitment to the proof artifact.
3. Optionally sign and publicly timestamp the certificate to establish evidence of possession.
4. Continue studying the proof privately, then publish the proof and a human-readable exposition when ready.

The certificate is evidence of possession, not authorship or originality. Academic priority, credit, publication requirements, and any disclosure deadlines remain matters for the mathematical community.

## Goals

- Verify private Lean proofs of independently specified public theorems.
- Bind each certificate to the intended theorem, trusted definitions, and permitted axioms.
- Keep the proof and private dependencies out of public outputs.
- Allow certificate verification without Lean, Mathlib, or the original proof installed.
- Reuse existing proof-checking and cryptographic infrastructure rather than implement a new Lean kernel or ZK proof system.
- Provide a local-first, reproducible command-line workflow with no mandatory server, blockchain, or remote proving service.
- Eventually support large Mathlib-based proofs, reusable certified environments, and signed, timestamped discovery announcements.

### Non-goals for the initial prototype

Automatic theorem proving, tactic execution inside the zkVM, arbitrary Lean project compatibility, custom cryptographic circuits, a discovery registry, and support for Millennium Prize-scale proofs are outside the initial scope. The prototype will not determine whether a formal statement faithfully represents an informal conjecture or whether a claimant actually discovered a proof.

## How it works

Lean elaboration and tactic execution happen outside the zkVM. The resulting proof terms and their required declarations are exported and passed as private input to a deterministic verification program inside the zkVM. The public challenge is independently defined and authenticated. The guest checks both mathematical validity and correspondence with that challenge before committing a public claim to the receipt journal.

```mermaid
flowchart TD
    A[Private Lean proof] --> B[Lean 4 + lean4export]
    B --> C[Private proof export]
    D[Public challenge and trusted environment] --> E
    C --> E
    subgraph VM[zkVM guest]
        E[Authenticate statement, definitions and axiom policy]
        E --> F[Nanoda kernel verification]
        F --> G[Commit proof artifact and public claim]
    end
    G --> H[RISC Zero receipt]
    H --> I[Independent public verifier]
    D --> I
    J[Pinned guest image ID and verifier policy] --> I
```

The host and exporter are not trusted to report success: the guest must check the actual witness and bind the checked bytes to the public claim. A valid receipt attests to execution of a particular guest program; it does not establish that every possible implementation of the checker is sound.

### Public and private inputs

| Public | Private |
| --- | --- |
| Canonical challenge and theorem identifier | Elaborated proof terms |
| Trusted environment identifier and axiom policy | Private auxiliary declarations and lemmas |
| Expected guest image ID and protocol version | Exported proof package |
| Proof commitment | Fresh commitment randomness |
| Claimant public key (optional discovery layer) | Claimant signing key (host only, never passed to the guest) |

Only an explicitly specified public claim is written to the journal. The privacy properties of the chosen receipt type, execution metadata, logs, and local proving infrastructure must also be evaluated before using sensitive proofs.

## Technical stack

The application is intended to be a Rust Cargo workspace. Lean remains an external dependency for preparing proofs; the certificate verifier itself should be Rust-only.

| Component | Proposed dependency | Role |
| --- | --- | --- |
| Language / build | [Rust](https://www.rust-lang.org/) / Cargo | Host, guest, checker and CLI |
| Proof preparation | [Lean 4](https://github.com/leanprover/lean4), [lean4export](https://github.com/leanprover/lean4export) | Elaborate and export proof terms |
| Independent kernel | [`nanoda_lib`](https://github.com/ammkrn/nanoda_lib) | Parse and typecheck exported declarations |
| Reference checker | [`lake comparator` / `lake check`](https://reservoir.lean-lang.org/@leanprover/Comparator) | Reference behavior and differential testing |
| ZK backend | [`risc0-zkvm`](https://crates.io/crates/risc0-zkvm), [`risc0-build`](https://crates.io/crates/risc0-build) | Guest compilation, proving and receipt verification |
| Serialization | [`serde`](https://crates.io/crates/serde), [`serde_json`](https://crates.io/crates/serde_json) | Input parsing and interchange; explicit canonical encoding for hashed data |
| Hashing | [`sha2`](https://crates.io/crates/sha2) | Challenge identifiers and salted proof commitments |
| Randomness | [`rand`](https://crates.io/crates/rand) | Cryptographically secure commitment randomness |
| CLI | [`clap`](https://crates.io/crates/clap) | Command-line interface |
| Error handling | [`anyhow`](https://crates.io/crates/anyhow), [`thiserror`](https://crates.io/crates/thiserror) | Host diagnostics and typed checker errors |
| Signatures (later) | [`ed25519-dalek`](https://crates.io/crates/ed25519-dalek) | Signed discovery claims |

Dependencies are candidates, not a locked manifest. The first implementation will pin mutually compatible Lean, exporter, Nanoda, Rust, and zkVM versions. Guest dependencies should be kept minimal and tested against the zkVM target. [SP1](https://github.com/succinctlabs/sp1) is a possible alternative backend if porting or performance constraints warrant it.

## Proposed repository layout

```text
zklean/
├── Cargo.toml
├── Cargo.lock
├── README.md
├── crates/
│   ├── zklean-core/       # Challenge, witness and certificate types
│   ├── zklean-checker/    # Nanoda adapter and challenge validation
│   ├── zklean-guest/      # Minimal zkVM verification program
│   ├── zklean-host/       # Guest build, proving and receipt verification
│   └── zklean-cli/        # User-facing commands
├── examples/
│   └── and_comm/
│       ├── Challenge.lean
│       └── Solution.lean
├── tests/
│   ├── fixtures/         # Valid and adversarial exports
│   └── integration.rs
└── docs/
    ├── protocol.md
    └── security.md
```

This is a target layout; these files and crates do not yet exist as part of this design. The checker should be usable both natively and inside the guest so that mathematical validation can be tested and benchmarked without running the prover.

## Intended usage

The first end-to-end demonstration will prove a small theorem that requires no Mathlib imports.

**Public challenge (`Challenge.lean`):**

```lean
theorem challenge (P Q : Prop) : P ∧ Q → Q ∧ P := by
  sorry
```

**Private solution (`Solution.lean`):**

```lean
theorem challenge (P Q : Prop) : P ∧ Q → Q ∧ P := by
  intro h
  exact ⟨h.right, h.left⟩
```

The public challenge file is a statement template only. Its `sorry` is not an authorized axiom, must never become a trusted theorem in the guest environment, and must not be accepted as a solution. The initial guest will use a fixed, independently prepared challenge representation containing the target type and authenticated dependencies, rather than importing the placeholder as a proven declaration.

### Generate a certificate

The proposed CLI will eventually orchestrate Lean export, private witness construction, and local ZK proving:

```sh
zklean prove \
  --challenge Challenge.lean \
  --solution Solution.lean \
  --output discovery.zk
```

### Verify a certificate

```sh
zklean verify \
  --challenge challenge.json \
  --certificate discovery.zk
```

Here `challenge.json` is the independently prepared canonical challenge artifact, not an untrusted description embedded by the prover. The verifier must also obtain the approved guest image ID and verification policy from a trusted release or configuration. A future convenience command may prepare such an artifact from a Lean challenge using a pinned toolchain.

The expected result is successful verification of the receipt and its public claim without requiring the original proof. The commands are interface sketches and **are not currently runnable**. There are no installation instructions until the initial Cargo workspace and compatible toolchain have been established.

## Certificate protocol

A candidate v0 relation is defined over a public challenge `T`, authenticated environment `E`, axiom policy `A`, private proof package `P`, and private random nonce `r`.

A guest may emit a success claim only if:

```text
check_kernel(E, P)                         = success
check_target(E, P, T)                      = success
check_axiom_policy(E, P, A)                = success
C = SHA256(encode("zklean:proof:v0", challenge_id, P, r))
```

`encode` denotes an unambiguous, versioned encoding with domain separation and length-delimited variable fields. `P` is the exact private package checked by the guest. The challenge ID commits to the canonical target type, its trusted environment, and the full axiom policy. Names alone are not sufficient to identify declarations or axioms.

The guest will write a structured public claim containing the protocol version, challenge ID, and commitment `C` to its journal. The certificate will contain the receipt and the metadata needed to interpret it; untrusted metadata is never authoritative. The verifier must validate the receipt against an independently pinned guest image ID, decode the authenticated journal, and compare the claim to its independently expected challenge and policy.

The commitment uses fresh, secret randomness to avoid exposing predictable proof artifacts through hash guessing. The witness holder must retain the original package and nonce to open the commitment later.

### Discovery announcement (planned extension)

A future discovery profile will bind the claimant's public key into the guest's public claim and commitment, then sign the complete canonical claim and receipt digest with the corresponding private key. A publicly auditable timestamp or append-only log can record the signed certificate. This prevents straightforward relabeling of another claimant's certificate, but does not prevent theft, delegation, or collusion.

Upon disclosure, the claimant can publish the original package and nonce so that third parties can check the commitment and independently validate the Lean proof. A rewritten proof may be published separately; it need not have the same commitment as the original artifact.

A receipt by itself is not a timestamp, and a signature by itself is not evidence of proof authorship. Any formal proof-of-knowledge claim must be justified for the selected cryptographic backend and protocol.

## Security model

The prover controls the solution, export, host process, and any untrusted certificate metadata. The verifier trusts only its own challenge, approved guest identity, policy, and cryptographic verification implementation. The design must fail closed on invalid or unsupported inputs.

Key requirements:

- **Statement binding:** authenticate the full target expression and universe parameters, not merely its name or pretty-printed text.
- **Environment integrity:** preserve the exact trusted definitions, inductive declarations, and other required dependencies; reject unauthorized replacement or shadowing of public declarations.
- **Axiom policy:** authenticate permitted axioms by declaration and type, check transitive dependencies, and reject `sorryAx`, unauthorized axioms, and any kernel extensions that violate the configured trust policy.
- **Kernel validity:** check all relevant private declarations and ensure the target has an actual checked proof term; reject malformed or unsupported exports.
- **Receipt validity:** require a genuine, fully resolved successful execution of the approved guest. Reject development-mode or fake receipts, unexpected image IDs, and mismatched journals.
- **Commitment integrity:** compute the commitment over the same bytes that were checked, using deterministic framing and fresh cryptographic randomness.
- **Privacy:** use an appropriate zero-knowledge proving configuration, avoid publishing private logs or traces, and evaluate size, timing and other metadata leakage. Prefer local proving for sensitive witnesses.

For the first prototype, the fixed guest will authenticate its challenge and public dependencies directly. A generalized comparator-equivalent checker is a separate milestone; passing native kernel typechecking alone is not sufficient for that claim.

### Adversarial tests

| Test case | Required result |
| --- | --- |
| Valid proof of the approved challenge | Accept |
| Valid proof of a different theorem | Reject |
| Challenge placeholder or solution containing `sorry` | Reject |
| Unauthorized or retyped whitelisted axiom | Reject |
| Modified public definition or inductive declaration | Reject |
| Malformed or unsupported export | Reject |
| Altered receipt, journal, challenge ID or guest image ID | Reject |
| Fake / development-mode receipt | Reject |
| Commitment opening using a modified package or nonce | Reject |
| Relabeled signed claim (when identity binding is implemented) | Reject |

Tests will compare native and guest outcomes, and use the official Lean checker and comparator as independent reference points where appropriate. Resource limits, malformed serialization, and duplicate declaration handling also require explicit tests.

### Trust assumptions and limitations

Security depends on the soundness of the permitted Lean foundations and kernel, the correctness of the challenge formalization and guest wrapper, the compilation and reproducible-build path, and the cryptographic assumptions and implementation of the selected zkVM. Bugs in any of these components could invalidate a claim. Zero knowledge does not guarantee the absence of side-channel or operational leaks.

This project is not affiliated with the Lean or RISC Zero teams. It is not a substitute for public mathematical peer review and must not be represented as an audited system.

## Roadmap

### Phase 1 — Native checker

- [ ] Initialize the Rust Cargo workspace and pin compatible toolchains.
- [ ] Generate and retain public example exports with `lean4export`.
- [ ] Import Nanoda and verify an exported theorem from an in-memory buffer.
- [ ] Compare acceptance and rejection against Lean and its comparator.

### Phase 2 — First genuine ZK certificate

- [ ] Compile the minimal Nanoda adapter for the RISC Zero guest target.
- [ ] Resolve filesystem, threading, stack, and other portability issues as needed.
- [ ] Bind a fixed public theorem, environment, and axiom policy inside the guest.
- [ ] Generate and independently verify a real zero-knowledge receipt for the example theorem.
- [ ] Confirm that false witnesses cannot produce a valid success receipt and that the public output does not contain private proof bytes.

### Phase 3 — Generalized verification and CLI

- [ ] Implement canonical challenge encoding and proof commitments.
- [ ] Implement statement and environment comparison for externally supplied challenges.
- [ ] Add adversarial fixtures, strict parsing, and fail-closed verification tests.
- [ ] Implement `prove` and `verify` CLI commands and reproducible guest builds.

### Phase 4 — Compatibility and scaling

- [ ] Establish a benchmark suite of increasingly complex Lean and Mathlib theorems.
- [ ] Measure native checking time, guest cycles, proving time, peak memory, verification time, and certificate size.
- [ ] Investigate authenticated, reusable library environments to avoid rechecking the full dependency graph for each proof.
- [ ] Investigate recursive aggregation of dependency-ordered checking batches, with authenticated environment transitions.

### Phase 5 — Discovery protocol

- [ ] Add claimant-bound commitments and Ed25519 signatures.
- [ ] Define timestamping, certificate publication, and commitment opening formats.
- [ ] Explore transparent registry integration and voluntary disclosure policies.
- [ ] Obtain independent security review before supporting real-world discovery claims.

**First engineering milestone:** successfully check one genuine exported Lean theorem inside a RISC Zero guest, with the intended challenge bound to the guest's execution, then generate and independently verify a real receipt. This will establish whether the proposed integration is viable before investing in the larger protocol.

## Contributing

Early contributions should focus on the native checker, guest portability, reproducible fixtures, differential tests, and performance measurement. Keep experimental work small and avoid implementing cryptographic primitives from scratch. Document any kernel feature that is unsupported or any assumption that changes the acceptance policy.

Please do not include unpublished or confidential mathematical proofs in public issues, test fixtures, or logs.

## Related work

- [zkPi: Proving Lean Theorems in Zero-Knowledge (2024)](https://eprint.iacr.org/2024/267) — Evan Laufer, Alex Ozdemir, and Dan Boneh. A direct research precedent for proving knowledge of Lean proofs without revealing them.
- [Nanoda](https://github.com/ammkrn/nanoda_lib) — independent Lean 4 kernel implemented in Rust.
- [Lean Comparator](https://github.com/leanprover/comparator) — reference for challenge matching and independent proof verification; now integrated into Lean's Lake tooling.
- [lean4export](https://github.com/leanprover/lean4export) — exports Lean declarations for independent checking.
- [RISC Zero zkVM documentation](https://dev.risczero.com/api/zkvm) — general-purpose verifiable computation and proof composition.
- [Mathlib](https://github.com/leanprover-community/mathlib4) — the Lean mathematical library and a future benchmark target.

The project does not claim to invent zero-knowledge theorem proving. Its intended contribution is a practical comparator-inspired, zkVM-based verification workflow and a discovery certificate protocol suitable for the emerging needs of AI-assisted mathematics.

## License

Project license: **to be determined**. No open-source license is granted by this README. Upstream dependencies remain subject to their respective licenses.
