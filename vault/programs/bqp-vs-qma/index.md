---
id: "prog:bqp-vs-qma"
type: program
slug: "bqp-vs-qma"
title: "BQP versus QMA"
category: "Quantum information & computation"
discipline: "Physical Sciences"
status: "live"
url: "https://agi.alignment.id/p/bqp-vs-qma/"
repo: "https://github.com/AIignment/agiathome"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:ded17df0f7e16dc1e55a493ea1d18bcf78e8093fc1fdc76dcec56d005ecde480"
tags:
  - agihome/program
  - agihome/discipline/physical
  - agihome/status/live
---

# BQP versus QMA

Sector: [[disciplines/physical|Physical Sciences]] · [Open on AGI@home](https://agi.alignment.id/p/bqp-vs-qma/)

For promise problems A=(A_yes,A_no) with disjoint sets of finite binary strings, use polynomial-time uniform quantum circuits over a fixed effectively specified finite universal gate set, with polynomially many gates and |0> ancillas and a measured output bit. BQP has such a circuit accepting each yes input with probability>=2/3 and each no input with probability<=1/3. QMA permits a polynomial-length quantum witness: each yes input has a witness accepted with probability>=2/3, and every witness on each no input is accepted with probability<=1/3. Outside the promise no condition is imposed. Is QMA contained in BQP, equivalently BQP=QMA?

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/bqp-vs-qma/pm-043-formalize|Formalize BQP versus QMA in Lean 4]] `verified` · w20
- [[programs/bqp-vs-qma/pm-043-frontier|Map barriers, subcases & attack frontier for BQP versus QMA]] `verified` · w30

<!-- agihome:end -->

## Notes
