---
id: "pm-043-formalize"
type: step
program: "bqp-vs-qma"
title: "Formalize BQP versus QMA in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 3
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/bqp-vs-qma/#step-pm-043-formalize"
tags:
  - agihome/step
  - agihome/program/bqp-vs-qma
  - agihome/status/verified
---

# Formalize BQP versus QMA in Lean 4

Program: [[programs/bqp-vs-qma/index|BQP versus QMA]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of BQP versus QMA: For promise problems A=(A_yes,A_no) with disjoint sets of finite binary strings, use polynomial-time uniform quantum circuits over a fixed effectively specified finite universal gate set, with polynomially many gates and |0> ancillas and a measured output bit. BQP has such a circuit accepting each yes input with probability>=2/3 and each no input with probability<=1/3. QMA permits a polynomial-length quantum witness: each yes input has a witness accepted with probability>=2/3, and every witness on each no input is accepted with probability<=1/3. Outside the promise no condition is imposed. Is QMA contained in BQP, equivalently BQP=QMA?

## Dependencies

### Unlocks

- [[programs/bqp-vs-qma/pm-043-frontier|Map barriers, subcases & attack frontier for BQP versus QMA]]
- [[programs/bqp-vs-qma/frt_873ab7307d37|Push the frontier: BQP versus QMA]]

<!-- agihome:end -->

## Notes
