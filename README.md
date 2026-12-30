# Wallet and Login API Provider: Security Assessment

**Type:** Manual web application assessment under an authorized program
**Date:** December 2026
**Researcher:** [Artenis Alija](https://github.com/artenisalija)

> The company is not named. This page lists the procedures used and the checks that held. It is not a full account of the assessment: anything reportable goes only to the company, through its program.

---

## Overview

The business provides an API that other companies use to add user login and digital wallets to their products. The questions were whether one customer application could reach another, and whether signing rules could be avoided.

---

## Ground Rules

- Scope and rules read before any request
- No automated vulnerability scanners, brute force or denial of service
- Two developer applications and test users, all researcher-owned
- No funds in any wallet
- Every group of tests started from a working, valid request unless noted

---

## Procedures and Results

| Procedure | What was checked | Result |
|---|---|---|
| Tenant isolation | 34 read, write, signing and reference checks from one application against another, in both directions | All refused, with the same error as for an ID that does not exist |
| Request signature validation | Missing, altered, expired and foreign signatures | Refused |
| Multi-signer approval | One signer counted twice, or the same key listed twice | Refused |
| Privilege boundaries | Additional signer trying to rename, take over or export a wallet | Refused |
| Policy enforcement | Avoiding allow and deny rules with unusual number formats, letter case, padding and altered data | No bypass found |
| Login code handling | Reusing a code, or using it for another address or application | Refused |
| Token validation | Altered tokens, and tokens used in another application | Refused |
| Cross-user access | One user trying to read, sign with or rename another user's wallet | Refused |

**Not covered:** Transfers with real funds, multi-factor login, passkeys, wallet login, account recovery and several networks.

---

## How Results Were Confirmed

- **Control first.** Where possible, the action was shown to work for its rightful owner before it was tried from elsewhere.
- **Content over status codes.** The check was whose data came back and whether anything changed.
- **Inconclusive is not secure.** Tests that proved nothing either way are left out of the table.

---

## Lessons for Similar Systems

1. Sign the method, address, body and expiry together, so no part can be swapped.
2. Count distinct signers, not signatures.
3. Normalize values before comparing them with a rule.

---

A short assessment cannot prove that a platform has no vulnerabilities.

*Only test systems you own or have explicit permission to test.*
