# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 340, Part II — Does 22 occur as a greedy Sidon difference?

## Original statement

    Do two terms of the greedy Sidon sequence have difference $22$? In other words, are there positive integers $i<j$ with $a_j-a_i=22$?

## Source or original work

    Paul Erdős and Ronald L. Graham, Old and New Problems and Results in Combinatorial Number Theory (1980), printed pp. 52–53.

## Definitions and assumptions

    Start with $a_1=1$. For each $n\ge 1$, let $a_{n+1}$ be the least integer greater than $a_n$ for which the prefix remains Sidon. A set is Sidon when $u+v=w+z$ for elements of the set forces the unordered pairs with multiplicity to agree. In particular, sums such as $u+u$ are included. Write $A=\{a_n:n\ge 1\}$.
