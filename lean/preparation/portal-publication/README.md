# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 261 on a rational with continuum many weighted binary representations

## Original statement

    A representation of a rational number $x$ is an infinite strictly increasing sequence $a_1<a_2<\cdots$ of positive integers satisfying
    $$x=\sum_{k=1}^{\infty}\frac{a_k}{2^{a_k}}.$$
    Is there a rational number $x$ with at least $2^{\aleph_0}$ distinct representations?

## Source or original work

    T. F. Bloom, Erdős Problems, Problem 261, third question in the page version last edited 1 December 2025.

## Definitions and assumptions

    Count two representations as distinct when their sets of positive integer terms differ. Since $\sum_{j\ge 1} j/2^j=2$, each such series converges. The sum is required to equal the rational value $x$.

## Source attribution

Authors: T. F. Bloom

Location: Erdős Problems, Problem 261, third question. The page credits T. F. Bloom as the source editor. The historical proposer of this stronger wording is unverified.

Borwein and Loring constructed irrational examples. Tengely, Ulas and Zygadło and later Linmiao Xu obtained finite lower bounds on multiplicity for rational values.

Previous manuscript commit: `d191b00e61cf787066682f9d026457bf42b1d828`

## 中文题名

Erdős 第 261 题：有理数的连续统多个加权二进制表示

## 中文题面

有理数 $x$ 的一种表示是满足下式的严格递增正整数无穷序列 $a_1<a_2<\cdots$。
$$x=\sum_{k=1}^{\infty}\frac{a_k}{2^{a_k}}.$$
是否存在有理数 $x$，具有至少 $2^{\aleph_0}$ 种不同的表示？

## 中文假设

两种表示的正整数项集合不同时才算不同。由 $\sum_{j\ge 1} j/2^j=2$，这类级数都收敛。其和须等于有理数 $x$。

## 中文来源说明

T. F. Bloom 编，Erdős Problems 第 261 题，2025 年 12 月 1 日修订版的第三问。

## Mathematical value

The target asks for one rational value attaining continuum multiplicity, with each representation determined by its support.

## 中文价值说明

目标要求同一个有理数具有连续统多个不同表示。每个表示由其正整数项集合决定。
