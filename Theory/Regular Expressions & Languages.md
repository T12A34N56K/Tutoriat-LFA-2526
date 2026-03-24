## Outline 
1. [[#Languages]]
	1. [[#Finite Languages]]
	2. [[#Infinite Languages]]
2. [[#Regular Expressions]]
	1. [[#Representation of Language Operations]]
	2. [[#Languages of Regular Expressions]]
#### Links: [[lfa]], [[cs]], [[theory]]
## Languages
### Finite Languages
<span class="theorem">Theorem 1.1.</span>
>Any **finite language** can be **modeled by a DFA**.
<span class="proof">Proof</span>
>for every $w \in L$   => construct a NFA with disjunct states
>and define a '*root state*' with $\lambda$ - edges to all other 'initial states'
>transform the above **$\lambda$-NFA into NFA then into DFA**
### Infinite Languages
 <span class="theorem">Theorem 2.1.</span>
>Infinite Languages can be **either regulated(DFA) or unregulated.**

e.g.:
$L=\{a^{2k+1} \mid k \in \mathbb{N}\}$ *can* be modelled
$L=\{a^ib^i\mid i\geq 0\}$ *cannot* be modelled
## Regular Expressions
<span class='definition'>Definition 3.1</span>
>input language for many systems that process strings.  They **denote languages** .
>e.g.: grep (in UNIX), Lexical-analyzer generators (component of compiler that breaks source program into logical units, *tokens*)
>\* *star notation*: get an expression for all strings containing starred elements
<span class="definition">Definition 3.2.</span>
>**Regular Expressions** and **Finite Automata** define the same set of languages, also called <span class='uline'>Regular Languages</span>.
<span class='definition'>Definition 3.3 </span>
>The **set of all regular expressions** over $\Sigma$ is $R_\Sigma$.
<span class='theorem'>Theorem 3.1</span>
>A language $L$ **is regular** $\iff \exists E$ regular expression such that $L=L(E)$. 
### Representation of Language Operations 
1. *Union*  ($L\cup M$)
2. *Concatenation*  ($LM$)
3. *Closure / Star/ Kleene Closure* ($L^*$)
	- set of strings formed by **any number of strings** from $L$ (with repetitions) and **concatenating**
	- $\underset{i\geq 0}{\cup}L^i$ , where $L^0=\{\epsilon\}, L^1=L, L^i$ for $i>1$ is $LL..L$ $i$ times
	- e.g. $L=\{0,1\}, L^*$ represents all strings of $0$'s and $1$'s, including $\epsilon$ 
### Languages of Regular Expressions
>let $E$ be a Regular Expression, $L(E)$ the language it represents

<span class='definition'>Definition 3.4</span>
>$L(R)$ for a <span class='uline'>regular expression</span> $R$ is defined as follows:
#### Basis
1. $\epsilon, \emptyset$ **regular expression constants**  
	- $L(\epsilon)=\{\epsilon\}, L(\emptyset) = \emptyset$
2. $a$ is **any symbol** $\in\Sigma$, then $a$ is a regular expression
	- $L(a)=\{a\}$
#### Induction
>let $E,F$ be regular expressions
1. $R=E+F$ **regular expression**
	- $L(E+F) = L(E) \cup L(F)$
2. $R=EF$ **regular expression**
	- $L(EF) = L(E) L(F)$
3. $R=E^*$ **regular expression**
	- $L(E^*) = (L(E))^*$

>[!info] Expressions and Their Languages
>$L(E)$ denotes the language defined by an expression $E$.
>It is common to say "$E$", the expression, but refer to $L(E)$  instead.

*Example: Construct the regular expression that defines all strings that contain alternating $0$s and $1$s*: 
	$(\epsilon + 1)(01)^*(\epsilon+0)$ 
<span class='theorem'>Theorem 3.2 (Kleene) </span>
>If L is accepted by a DFA A, then $\exists E \in R_\Sigma$ such that $L(E)=L$ 
### DFA to Regular Expressions
#### Extended Finite Automaton
<span class='definition'>Definition 3.5</span>
>An **extended finite automaton** is a quintuple $(Q, \Sigma, \delta, s, f)$ where $Q,\Sigma,s$ defined as in an $\lambda$-NFA, and:
>$f$ is the **unique** final state ($f \neq s$)
>$\delta:Q\times Q\rightarrow R_\Sigma$ **total extended transition** function
#### Algorithm: State Elimination Technique
1. change FA -> EFA
2. Add **new start state** if *initial has incoming transpositions*
3. Add **new final state** if *there are multiple original final states*
4. Eliminate states in $Q-{s,f}$ one  by one
5. Eliminate (if applicable) $\delta (f,f)$ 