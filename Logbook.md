### Weeks 30 Nov - 20 Dec 2026

- embracing cargo-cryptolint (also in CI) and fix all suggestions
- rephrasing, double-checking, polishing of the second ZKP tutorial covering groth16 optimizations, trusted-setup, nova and zkVMs

### Weeks 15 Nov - 29 Nov 2026

- selective disclosure with admin-mandated dynamic auditor privacy pool
- selective disclosure with private token lifecycle inside
- final touch for second blogpost about fundamentals of ZKP

### Week 2 Nov - 8 Nov 2026

- selective disclosure with dynamic auditors, that could be revoked and that could be more than 1
  demonstrated for both groth16 and nova-slim
- selective disclosure with full token life cycle ala CIP 113
  demonstrated for both groth16 and nova-slim
- overall docs revamp

### Week 26 Oct - 1 Nov 2026

- BN254→BLS12-381 wrapping crate (zkVM/onchain) with tests/Verus/docs
- Artifact generation tool + full Data arg support in OpenVM/Jolt guests
- VRF/KDF e2e examples with encoders/runner/benchmarks
- CI, expanded testing, Verus specs, docs

### Week 18 Oct - 25 Oct 2026

- comprehensive docs reorganization and polishing
- Aiken hello_hash (SHA-256) is implemented and differential-tested against OpenVM and Jolt
- OpenVM (RV32IM) is E2E: build, keygen, setup, prove app/stark, verify; ~658 s app prove, ~547 KiB proof
- Jolt (RV64IMAC) is E2E: compile, preprocess, prove, verify; ~11.6 s, ~68.1 kB proof
- Both "Aiken-equivalent" guests are ported Rust logic, not actual UPLC execution
- UPLC artifact flow is only validated via the Aiken CLI
- implement UPLC/CEK evaluator guest on real .flat + differential test

### Week 21 Sep - 28 Sep 2026

- (selective-disclosure) Multi-User Batch Pool with Full Auditor Reveal
- aiken verifier handling batch proofs demonstrated
- (selective-disclosure) Revocable Predicate Proofs (Expiry + Revocation)
- (selective-disclosure) Anonymous Delegation & Proxy Re-Encryption
- (selective-disclosure) Recursive Proof Aggregation (Nova-Folded Batches)
- enabling Verus-power formal verification to Rust code via nix flake
- annotating r1sc and lagrange modules with Verus stuff
- verifying QAP engine invariants with Verus
- verifying FFI & parser safety with Verus
- verifying circom adapter with Verus

### Week 14 Sep - 20 Sep 2026

- creating second blogpost content (practical groth16 and nova systems - optimizations and towards trustless system)- first complete, but rough version
- multi-user private pools with audit capabilities: circuit and testing
- groth16-prover with batch proof capability (useful for multi-user pools)
- experiment with Rust-FFI-C++ for some isolated functionalities - here comparisons/benchmarking and CLI support to invoke that 

### Week 7 Sep - 13 Sep 2026

- creating cardano key ownership circom's circuit, e2e, benchmarking for strong case
- polished, checked once again every calculation, plus trim down ceremony part in zkp-from-fundamentals tutorial
- update rust to version 2024 and checked everything with 1.98

### Week 31 Aug - 6 Sep 2026

- (Step 1) Predicate Proofs with Aiken (selective disclosure) - in both groth16 and nova-slim e2e
- (Step 2) Twisted ElGamal Extension (selective disclosure) in both groth16 and nova-slim e2e
- (Step 3) Privacy Pools & Shielded Transactions (selective disclosure) in both groth16 and nova-slim e2e
- (Step 4) Compliant Shielded Transfer (Viewing-Key Auditor Reveal) in both groth16 and nova-slim e2e
- (Step 5) Compliant shielded transfer with full auditor reveal (amount + address) in both groth16 and nova-slim e2e
- clean and polish selective disclosure docs and make it more user friendly

In both Step 3, Step 4 and Step 5, the amount and the **address/identity are hidden**. Step 3 hides **identity + amount + transaction graph**. Step 4 hides the same, except the designated auditor (holding sk_audit) can **decrypt just the amount via the viewing key** — but not the **address/identity**. Step 5 hides the same, except the designated auditor (holding sk_audit) can **decrypt both amount and address**

### Week 17 Aug - 23 Aug 2026

- First working Lova implementation (lattice-based so quantum proof)
- Add sumcheck compression to nova-prover
- Implement slim proof Nova feature
- Add more testing, documentation, benchmarks and clean clis
- Add VRF using ZKP nova prover pipeline

### Week 11 Aug - 16 Aug 2026

- Nova NIFS implementation working
- add `groth16` and `nova` to clis and move nova-prover to separate crate
- add more benchmarks
- create Post-Quantum CIP that will use provers from here (https://github.com/cardano-foundation/CIPs/pull/1242)
- sketch first post-quantum prototype (`Lova`) being Nova derivative and that is lattice-based
- polishing ZKP tutorials that will end up as CF blog posts 
- starting `lova` impl

### Week 3 Aug - 10 Aug 2026

- Nova implementation working
- Randomized R1CS Test Fixtures
- refining/revisiting groth16-prover cli ``--help`` command
- add CardanoKeyOwnershipSMT
- make `trusted-setup`, `bls12-381` and `smt` seprate, small clis

### Week 28 July - 2 Aug 2026

- add **h-query scalar compression + parallel proof assembly** based implementation (known as Impl 7 and invoked via `--h_scalar`) for groth16 prover
- Cardano ownership e2e (with Ed25519Verify) use case demonstrated along with cardano-addresses - start tutorial about this
- take insights from F5 project
- plan for Nova family inspired next impl
- better code reuse and code cutting in groth16-prover
- revisit smt impl and cli
- `anonymous dropout` use case using both smt and zkp inside demonstrated
- revisit benchmarking and add Impl 7

### Week 21 July - 27 July 2026

- add sparse matrix based implementation for groth16 prover
- re-take all already blocked cases
- clean benchmarks
- move forward zeroj audit
- start 'ZKP from first principles' blogpost
- clean and clarify documentation even more
- enrich Step 3 in aiken/selective-disclosure

### Week 13 July - 20 July 2026

- polishing BLS12-381 blogpost
- adapting another groth16-prover optimizations and sketching plan for more
- circuit for Blake2b224 preimage and analysis of it
- circuit for Ed25519 verify and analysis of it
- circuit for RangeProof, e2e testing and documentation
- circuit for Poseidon preimage, e2e testing and documentation
- circuit for CardanoKeyOwnership and analysis of feasibility of it
- circuit for EdDSAJubJub, e2e testing and documentation
- revamping of selective-disclosure documentation and plan
- circuit for PoseidonMerkle, e2e testing and documentation
- add benchmarks for all 5 groth16-prover implementations
- take care of ptau in the context of testing

### Week 6 July - 12 July 2026

- groth16 sage etalon simple circuit pencil calculations 
- groth16-prover - dense monomial impl - rust and sage
- groth16-prover - FFT impl - rust and sage
- groth16-prover - FFT + Pippenger MSM impl - rust
- groth16-prover - FFT + Pippenger MSM impl + circom adapter - rust
- groth16-prover CLI
- Aiken groth16 verifier 
- propose cases/circuits to try
- document the whole pipeline : circom + groth16-prover CLI + Aiken verfier
- research MPC options
- come up with MPC - phase 0
- come up with MPC - phase 1
- come up with MPC - phase 2
- readjust whole documentation
- polish article about BLS12-381, context/kdf disclaimer/etc

### Week 30 June - 5 July 2026

- Selective disclosure proper research
- Citing academic survey paper
- Looking at SUI confidentiality transfers
- Looking at panther confidentiality capabilities 
- Designing minimal demonstration using groth16 and decomposing flow
- starting groth16-prover based on arkwork (rust-based)
- add golden groth16 sage impl
- decompose into steps that are to be compared in gorth16 impl and sage golden
- first analysis of zeroj' groth16 impl 

### Week 22 June - 28 June 2026

- Adding BBS part, with summary and examples in article1

### Week 8 June - 15 June 2026

- working on article1.md publication advertising the power of Aiken's BLS12-381 primitives
- BLS12-381 why it is interesting, how API looks like
- BLS summary, practical part worth exposing
- KDF summary, practical part worth exposing
- VRF summary, practical part worth exposing
- groth16 system and proofs 

### Week 1 June - 7 June 2026

- add kdf aiken project
- add aiken impl of pbkdf2 with testing
- try pbkdf2 with different hash function implementations and compare them wrt resource consumption
- document the usage and trade-offs between hash function usage
- implement `extract`, `expand` and `hmac` for `hkdf`
- add test vectors testing
- compare `hkdf` and `pbkdf2` from the point of view of budget
- explain why either `Argon2` or `Balloon` does not fit as on-chain solution
- code reshuffling and better code reuse between two implementations 
- add `gen_key_detail` and specialized `gen_key_hkdf` and `gen_key_pbkdf2`
- add public key derivation from secret key 
- BLS12-381 elliptic curve primitives used
- property testing for key derivation
- more hash function testing for hkdf
- README.md polishing

### Week 24 May - 31 May 2026

- Expand content and code examples on `Privacy-protected data structures` use case
- Expand content and code examples on `Leader election` use case
- Expand content and code examples on `Proof of prior possession` use case
- Expand content and code examples on `Non-interactive randomness` use case
- add mermaid based supportive figures
- a new section on `Private UTxOs`
- add property testing
- add the detailed comparison of `G1` vs `G2` group usage in the context of VRF and rationale of the implementation choice 

### Week 11 May - 18 May 2026

- polishing `help` command
- correcting the README.md and link the cli project correctly
- add identity and generator with description working for point in both groups
- add linear equation example of G1 group and show easiest homomorphic data encryption therein 
- add linear equation example of G2 group and show easiest homomorphic data encryption therein 
- document the essence and usage of `compress`/`uncompress`
- add `pairing` cmd with property and interoperable tests and docs
- add nonlinear equation solving example using `pairing` cmd
- add `neg` command with property and interoperability tests plus documentation 
- add `div` command with tests
- add `inv` command with tests

### Week 4 May - 10 May 2026

- updating to aiken stdlib 3.1.0 in all aiken projects
- adding cli-aiken interoperability tests for `sk_to_scalar`
- adding cli-aiken interoperability tests for `sk_to_pk`
- adding cli-aiken interoperability tests for `hash_to_group`
- add cli command `mul` for scalar multiplication for both groups
- adding cli-aiken interoperability tests for `scalar_mul`
- add cli command `add` for point addition for both groups
- adding cli-aiken interoperability tests for `point_add`
- add cli commnad `compress` for point compression for both groups
- adding cli-aiken interoperability tests for `compress`
- add cli commnad `uncompress` for point uncompression for both groups
- adding cli-aiken interoperability tests for `uncompress`

### Week 20 Apr - 1 May 2026

- adding `generate-seed`, cryptographic secure, with tests, cli, in `cli` 
- adding `hkdf` according to RFC 5869 with tests, cli, in `cli` 
- adding `pk` public key from sk in `cli` 
- adding `scalar` in `cli` 
- adding `sig` signature in `cli` 
- adding `verify` in `cli` 
- polish `help` to be AI agentic friendly
- add property testing and polish docs

### Week 6 Apr - 12 Apr 2026

- implement `keys_from_secret`, `encode_to_curve`, `point_to_string`, `nonce_generation`, `challenge_generation` and `prove` functions using them all for VRF Aiken implementation
- implement `decode_proof` and `proof_to_hash` functions using them all for VRF Aiken implementation
- implement `validate_key` and `verify` functions using them all for VRF Aiken implementation
- showing example full-path VRF usage using lib primitives
- updating README.md significantly
- adding `Privacy-protected data structures` use case with test using VRF primitives
- adding `Leader selection` use case with test using VRF primitives
- adding `Proof of prior possession` use case with test using VRF primitives
- adding `Non-interactive randomness` use case with test using VRF primitives

### Week 16 Mar - 22 Mar 2026

- make `publickey-aggregation-case` project work correctly in the end. It contains `aggregate_publickeys` and `aggregate_publickey_verify` methods cleaned and using `PublicKeyAggregated` that work with the latest 0.4.0 release of `ilap/bls`. It was shown how it works with Basic BLS mode, why it cannot work practically with `Aug` and `Pop` mode. Also rogue case was demonstrated.
- polishing overall structure of repo documentation
- adding Aiken basic BLS12-381 primitives usage docs

### Week: 16 Feb - 23 Feb 2026

- bumping use case to api breaking 0.4.0 release of https://github.com/ilap/bls 
- raising https://github.com/ilap/bls/issues/6
- as in `0.4.0` publickey aggregation was removed as it is not contained in bls standard, `publickey-aggregation-case` project is added in `aiken` directory.
  It contains `aggregate_publickeys` and `aggregate_publickkeys_verify` along with `PublicKeyAggregated` defined that work with
  `0.4.0` release of ilap/bls
- revamping of all docs in the aftermath of `0.4.0` many breaking changes
- adding many examples of usage `bls_extra` lib defined in `publickey-aggregation-case` with `ilap/bls` 

### Week: 9 Feb - 15 Feb 2026

- motivating the author to update https://github.com/ilap/bls 
- adding aiken examples of using https://github.com/ilap/bls in aiken dir
- showing both signature and public keys aggregation cases
- exemplifying vulnerability when using basic bls version
- showing that augmented bls addresses the vulnerabilities present in basic version
- raising https://github.com/ilap/bls/issues/4
- raising https://github.com/ilap/bls/issues/5
- Adding more examples for augmented and pop in aiken use case project

### Week: 26 Jan 2026 - 31 Jan 2026

- adding bls12-381 curve standard for reference: draft-irtf-cfrg-pairing-friendly-curves-12
- detailed bls12-381 curve parameter comparison of `Sagemath` impl with the standard

### Week: 19 Jan 2026 - 25 Jan 2026

- refining and polishing all content and math formulas 
- adding sage file with bls12-381 definitions to be loaded with pairing helper
- demonstrating usage of the pairing primitive in the context of signing and verification in `Sagemath`
- demonstrating aggregate signature case in `Sagemath`
- demonstrating aggregate public key case in `Sagemath`
- adding proper standard reference and text and start working on golden data of the components

### Week: 12 Jan 2026 - 18 Jan 2026

- creating the repo and adding overview documentation
- adding running instructions in `SageMath`
- adding bls12-381 curve instruction in `SageMath`
- adding bls12-381 curve paring instruction in `SageMath`
- linking representative BLS references which the repo will comply with 
