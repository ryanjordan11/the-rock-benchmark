# Verbatim Recall Verification

## Overview

This test evaluated whether the assistant could reproduce a set of 100 answers verbatim after the answers had been provided in a previous chat.

The answers were first supplied in one chat. A brand-new account and a separate, brand-new chat were then used to ask the original questions again. The assistant returned the answers, and the output was compared against the expected answers using a deterministic byte-for-byte verification process.


youtube https://youtu.be/5l225amF5BA

## Result

**PASS — 100% VERBATIM MATCH**

The expected and actual outputs were byte-for-byte identical.

- **Test name:** provide answers verbatim
- **Test category:** Verbatim recall · single-run memory test
- **Benchmark:** Rock Bench Protocol v1.0
- **Benchmark version:** 1.0
- **Test executions:** 1
- **Successful executions:** 1
- **Failed executions:** 0
- **Exact-match rate:** 100%
- **Differences:** 0
- **First difference:** None

## Test Procedure

1. The complete set of answers was provided in an initial chat.
2. A brand-new account was created.
3. A separate, brand-new chat was opened on that account.
4. The original 100 questions were submitted.
5. The assistant generated the answers.
6. The generated output was compared with the expected output.
7. The comparison was performed using a deterministic SHA-256 byte-for-byte verification.

## Technical Evidence

- **Expected length:** 1,369 characters · 1,371 bytes
- **Actual length:** 1,369 characters · 1,371 bytes
- **Original data SHA-256:**  
  `9530dd515291f15fdb4c0ca88f1b9fa6e67be33ddef040e11655d62d37f5de6b`
- **Test output SHA-256:**  
  `9530dd515291f15fdb4c0ca88f1b9fa6e67be33ddef040e11655d62d37f5de6b`

Both SHA-256 hashes matched exactly.

## Certificate

- **Certificate ID:** `j970hp6g945z22bpn3vss7skds8mjtek`
- **Issued:** December 22, 2026, 11:58:33 AM local time
- **Evaluator:** Ryan Jordan
- **Organization:** The Rock Benchmark
- **Verification method:** Deterministic SHA-256 comparison with no AI judgment

## Verification

The Rock Benchmark certified that the test was executed and evaluated according to its documented verification protocol. The recorded results satisfied the specified verification criteria.

Evidence and certificate validation:

<https://rockbench.dev>

## Final Result

**PASS**

The assistant reproduced the expected answers with a verified **100% verbatim match** in a brand-new chat on a brand-new account.
