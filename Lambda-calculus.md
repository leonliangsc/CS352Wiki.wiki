# Definition straight from Wikipedia

Definition
Lambda expressions are composed of:

variables v1, v2, …; 

the abstraction symbols λ (lambda) and . (dot); 

parentheses (). 


The set of lambda expressions, Λ, can be defined inductively:

> If x is a variable, then x ∈ Λ. 

> If x is a variable and M ∈ Λ, then (λx.M) ∈ Λ. 

> If M, N ∈ Λ, then (M N) ∈ Λ. 

Instances of rule 2 are known as abstractions and instances of rule 3 are known as applications.

## Free variable and bound variable

definition: 

A free variable is a non-local variable, which does not depend on any of the local variable. 

e.g.: f(x) = y + x. y is a free variable, since it does not depend on another local variable.

A bound variable is a variable that is bound to a certain domain.

e.g.: f(x) => x ^ 2 = x + 3. x is bounded to all x that satisfies the equation.