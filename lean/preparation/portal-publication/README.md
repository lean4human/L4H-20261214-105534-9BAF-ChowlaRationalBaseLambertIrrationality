# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Chowla’s conjecture on the irrationality of Lambert series at rational bases

## Original statement

    Chowla conjectured that for every rational number $t>1$, the common value of the two convergent series
    
    $$
    \sum_{n=1}^{\infty}\frac{1}{t^n-1}=\sum_{n=1}^{\infty}\frac{\tau(n)}{t^n}
    $$
    
    is irrational. Here $\tau(n)$ is the number of positive divisors of $n$.

## Source or original work

    S. Chowla, Proceedings of the National Institute of Sciences of India, vol. 13 (1947), p. 171. P. Erdős restates the positive case in New Advances in Transcendence Theory (1988), p. 102. Erdős Problems, no. 1049.

## Definitions and assumptions

    The base satisfies $t\in\mathbb{Q}$ and $t>1$. Both sums start at $n=1$ and are taken in $\mathbb{R}$.

## Source attribution

Authors: Sarvadaman Chowla

Location: Chowla (1947), p. 171, first series at positive rational arguments. Erdős (1988), print p. 102, the conjecture for rational bases greater than one. Erdős Problems, no. 1049.

Sarvadaman Chowla proposed the conjecture in 1947. Paul Erdős proved the positive integer-base case in 1948 and restated the conjecture for rational bases greater than one in 1988. Peter Bundschuh and Keijo Väänänen give a sufficient condition for a range of rational bases in Theorem 2 of their 1994 paper. Will Cook formalized the integer-base case.

Previous manuscript commit: `717048f595ae36b1d3e178f1171d9a1a453ebe85`

## 中文题名

Chowla 的有理底数 Lambert 级数无理性猜想

## 中文题面

Chowla 猜想，对每个大于一的有理数 $t$，下面两个收敛级数的共同和都是无理数。

$$
\sum_{n=1}^{\infty}\frac{1}{t^n-1}=\sum_{n=1}^{\infty}\frac{\tau(n)}{t^n}
$$

其中 $\tau(n)$ 表示 $n$ 的正因子个数。

## 中文假设

底数满足 $t\in\mathbb{Q}$ 且 $t>1$。两个级数都从 $n=1$ 起求和，和取在 $\mathbb{R}$ 中。

## 中文来源说明

S. Chowla，印度国家科学院会刊第 13 卷（1947），第 171 页。P. Erdős 在《超越数论新进展》（1988）第 102 页转述正参数情形。Erdős 问题第 1049 题。
