## Outline 
1. [[#Boolean Operations]]
**2**. [[#Algebraic Operations]]
2. [[#Analytical Operations]]
#### Links: [[lfa]], [[cs]], [[theory]]
>let $L, M$ two regular languages over an alphabet $\Sigma$ 
## Boolean Operations
1. $L \cup M$ contains **all strings in either or both of $L$ and $M$**
	- use an $\epsilon$-NFA to connect the two languages 
2. $L \cap M$ contains **all strings in both of $L$ and $M$**
	1. ([[DeMorgan's laws]]) $L \cap M = \overline{\bar{L}\cup\bar{M}}$ 
	2. **Construction proof:** let $A=A_L\cap A_M$ a DFA, where 
		- $A_M=(Q_M, \Sigma, \delta_M, q_M, F_M)$  and $A_L=(Q_L, \Sigma, \delta_L, q_L, F_L)$
		- $A=(Q_L\times Q_M, \Sigma, \delta, (q_L,q_M), F_L\times F_M)$  
		- the states of A are **pairs of states from both $A_L$ and $A_M$** 
3. $\bar{L} = \Sigma ^*-L$  contains **all strings in $\Sigma^*$ that are not in L**
	- $L=L(A)$ , A=(Q, $\Sigma$, $\delta$, $q_0$, F)
		- where A is **complete DFA** (there are no missing transitions, i.e. $\forall w\in \Sigma^*, \hat{\delta}(q_0, w) \in Q$)
	- $\bar{L} = L(B)$ , B=(Q, $\Sigma$, $\delta$, $q_0$, Q-F) 'complement DFA' for A (**finite states for B are non-accepting states of A**) 
## Algebraic Operations
1. LM, the concatenation
2. L*
	- proof is trivial 
3. $L-M$ contains **all strings in $L$ but not in $M$**
	- $L-M = L \cap \bar{M}$ ([[#Boolean Operations]])
## Analytical Operations
1. $L^R$, the reversal, contains **all strings in L, written backwards**
	- let E the regular expression defining L
		- $L(E^R)=(L(E))^R$ 
	- **Construction proof:** 
		- **reverse all transitions** for the associated DFA
		- the **unique final state** is the **original start state** 
		- the **unique start state** with multiple **$\epsilon$-transitions to all final states**
2. $h(L) = \{h(w) | w \in L\}$,homomorphism, **substitution of a string for each symbol** 
	- $\forall w=a_1a_2...a_n\in\Sigma$, $h$ a homomorphism on $\Sigma$, then $h(w)=h(a_1)h(a_2)...h(a_n)$ i.e. *apply $h$ to each symbol then concatenate.* 
	- $L=L(R), R$ regular expression, we claim that $h(R)$ **defines** $h(L)$, i.e. $L(h(E)) = h(L(E))$ 
