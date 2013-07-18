[[SeparationOfMechanismAndPolicy]] is a concept that provides flexibility to systems by making a distinction between things that implement **how** work is done and things that implement **what** work there is to do. The term is most familiarly used as part of "The Art of Unix Programming". It is commonly used to describe designs of operating systems.

A significant benefit to this approach is the separation of things that change differently. The effect of this separation is allows for different policies to use the same mechanisms. Additionally, new policies can be conceived and tested without impacting existing ones, which reduces risk.

This can also be called _separating interfaces from engines_.

## Mechanism

How a thing is done to complete a task (which could be a policy). The principle of separation requires that the mechanism should never dictate constraints to the policy.

## Policy

What a thing needs to do. A policy is intended to be a bit more dynamic as the it has a higher rate of churn.

## Random Thoughts

* The Decorator pattern simply implements a policy around how a class should be used.

## Further Reading

* [Policy vs. Mechanism](https://sites.google.com/site/mylokesh/policyvsmechanism)
* [Separation of Mechanism and Policy - wikipedia](http://en.wikipedia.org/wiki/Separation_of_mechanism_and_policy)