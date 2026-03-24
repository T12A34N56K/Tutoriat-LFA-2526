#### Links: [[theory]], [[cs]], [[lfa]]
## Outline 
1. [[#Formal Definitions]]
2. [[#Deterministic finite automata]]
3. [[#Nondeterministic finite automata]]
4. [[#Lambda-Nondeterministic finite automata]]
## Formal Definitions
**Automata**	
	*states and transitions among states in response to input*
	(Q, $\Sigma$, $\delta$, $q_0$, F)
	Q <-> *possible states*, finite non-empty set
	$\Sigma$ <-> *alphabet*, finite nonempty set of symbols
		$\Sigma^k \ni w$, where $|w|$ = k and $w \in \Sigma$  
		*obs.*
			$\Sigma^0$ = { $\lambda$ }
		$\Sigma^*$ is the set of all strings over the alphabet $\Sigma$
	$\delta : Q \times \Sigma \rightarrow Q$  <-> *transition function*, or, can be viewed as $\delta\subseteq Q\times\Sigma\times Q$  is a *finite transition relation*     
	$q_0$ <-> *initial state* 
	F $\subseteq$ Q <-> *final states* (accepted states)

**Words**
	$w$, a word (or string) <-> finite sequence of symbols chosen from the automata alphabet.
	$\lambda$, the *empty word* <-> string with zero occurrences of symbols from any alphabet
	 $|w|$, the *length of a word* <-> number of positions (_colloquially symbols_) in a word

**Languages**
	a set of words from some $\Sigma^*$ alphabet 
	most commonly Languages are defined by certain rules:
		L = {$w$ | $w$ has x property} 

**Extended transition function**
	a function that *describes what happens when we start in any state and follow any sequence of inputs*, $\hat{\delta}$, where $\hat{\delta}(q_0, \lambda)=q_0$    

**Execution Ends**
- *acceptance* <- $\exists$ computation of word that leads to a valid final state
- *rejection* <- $\forall$ possible computations $\nexists$ that lead to a valid final state for the word

**Lambda-Closures**
	a state *q is enclosed* by following *all $\lambda$ transitions out of q* and any $\lambda$-transitions from other states to which we can arrive by this method
## Deterministic finite automata 
**Main Idea:** 
- remembers current state
- finite set of states, finite set of input symbols, one start state, finite set of accepting states
- is in a *one and only one state* after any sequence of inputs
- for M a DFA,  L(M) = {$w$ |  $\hat{\delta}(q_0,w)\in F$}  
	- if L(M) = L => L is a *regular language*
## Nondeterministic finite automata  
##### Main Idea
- same as DFA except that $\delta$ is defined a $\delta:Q\times\Sigma\rightarrow2^Q$, i.e. can be in *several states at once*
- any NFA can be *re-written as a DFA* $\Leftrightarrow$ NFA accepts regular Languages, like DFA
- for M an NFA,  L(M) = {$w$ |  $\hat{\delta}(q_0,w)\cap F \not=\varnothing$} , i.e *L(M) is the set of words in $\Sigma^*$ s.t. $\hat{\delta}$ contains at least once accepting state*
## Lambda-Nondeterministic finite automata
##### Main Idea
- an NFA allowed to make a *transition without any input*
	- hence, same definition except that $\delta:Q\times\Sigma\cup\set\lambda\rightarrow2^Q$
- does not expand the class of Languages that can be accepted by FAs (only *programming convenience*)
#### <font style="color:plum;font-style: italic">Theorem 1.1.</font>
>A language $L$ is **accepted by some $\lambda$-NFA** $\iff L$ is **accepted by some DFA**.  (*any DFA has an equivalent $\lambda$-NFA and vice-versa*)`