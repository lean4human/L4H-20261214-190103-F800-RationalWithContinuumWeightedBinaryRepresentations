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

    Paul Erdős, Problems, Mathematica Balkanica 4.33 (1974), printed page 204, item 8.3. Erdős Problems 261 restates this as its third question.

## Definitions and assumptions

    Two representations are distinct exactly when their sets of positive integer terms differ. The identity $\sum_{j\ge 1} j/2^j=2$ implies that every such series converges over the reals. Its sum is required to equal the rational number $x$.

## Source attribution

Authors: Paul Erdős

Location: Mathematica Balkanica 4.33 (1974), printed page 204, Problem 4.33.8, item 8.3.

Paul Erdős posed the continuum question in 1974. T. F. Bloom edits the later Erdős Problems catalogue. Borwein and Loring gave irrational examples. Tengely, Ulas and Zygadło and later Linmiao Xu gave finite lower bounds for rational values.

Previous manuscript commit: `3055e1d3f50ed5244ed29ee2f384ee12961de9a5`

## 中文题名

Erdős 第 261 题：有理数的连续统多个加权二进制表示

## 中文题面

有理数 $x$ 的一种表示是满足下式的严格递增正整数无穷序列 $a_1<a_2<\cdots$。
$$x=\sum_{k=1}^{\infty}\frac{a_k}{2^{a_k}}.$$
是否存在有理数 $x$，具有至少 $2^{\aleph_0}$ 种不同的表示？

## 中文假设

两种表示不同，当且仅当它们的正整数项集合不同。由 $\sum_{j\ge 1} j/2^j=2$ 可知，这类级数都在实数中收敛。其和须等于有理数 $x$。

## 中文来源说明

Paul Erdős，《Problems》，Mathematica Balkanica 4.33（1974 年）印刷第 204 页第 8.3 问。Erdős Problems 第 261 题第三问复述了该问题。

## Mathematical value

The target asks for one rational value attaining continuum multiplicity, with each representation determined by its support.

## 中文价值说明

目标要求同一个有理数具有连续统多个不同表示。每个表示由其正整数项集合决定。
