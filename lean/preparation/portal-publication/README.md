# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Can a fourth power and two squares with two possible shifts represent every positive integer?

## Original statement

    For a positive integer $n$, let $r(n)$ count the ordered quadruples $(x,y,z,w)$ with $x,y,z$ nonnegative integers and $w\in\{0,1\}$ satisfying
    $$n=x^4+y^2+\frac{z^2+11\cdot16^w}{60}.$$
    
    Is $r(n)>0$ for every positive integer $n$?

## Source or original work

    Zhi-Wei Sun gave the counts and the conjectures. JeremyDevs formalized the counting rule. ToshikiShimizu supplied one witness per positive input through ten thousand. Smaran Reddy Damugatla reported a larger computational check of existence.

## Definitions and assumptions

    The fraction must be an integer, so $60\mid z^2+11\cdot16^w$. The source denotes $r(n)$ by $a(n)$.
