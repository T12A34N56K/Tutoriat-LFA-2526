#### Links: [[lfa]], [[cs]], [[theory]]
<span class = 'theorem'>Theorem </span>
>let L be a regular language $\implies \exists n$ a constant dependent on L (most often, the number of states in $L$) such that:
>**$\forall w \in L$ such that $|w| \geq n$, and $w=xyz$ where:** 
1. $y \neq \epsilon \iff |y| \geq 1$ 
2. $|xy| \leq n$ 
3. $\forall k \geq 0$, the string $xy^kz \in L$ 
>i.e. in every word we can find a **nonempty string** y **not too far from the beginning for w** that can be **pumped**, i.e. repeating y any number of times (or deleting it for $k = 0$) keeps $w \in L$

![[Pasted image 20250322185634.png]]

where $w=a_1a_2...a_m, m \geq n$ 
- $x$ can be empty $\iff$ $i=0$
- $z$ can be empty $\iff$ $j=m=n$
- $y$ **cannot** be empty $\leftarrow$ $i\lt j$ 