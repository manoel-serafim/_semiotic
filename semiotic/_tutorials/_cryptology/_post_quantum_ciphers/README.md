---
description: ML-DSA, SLH-DSA, ML-KEM
---

# \_post\_quantum\_ciphers

Here we will provide explanation into a class of cryptographic algorithms meant to run on classical computers but that are capable of withstanding attacks that use powerful quantum computers.&#x20;

## Why

As we have seen in the last chapters, Shor's algorithm can be used to easily solve the problems that are the building blocks of classical asymmetric cryptography. Also, Grover's algorithm can be used as a tool to reduce complexity in brute-forcing symmetric ciphers. However, we have not (officially, openly) achieved quantum dominance _yet_ . So, **why** should you bother?

Simply put, because you do not bring a vault with your most precious possessions into a dangerous location. You do that, not because someone can immediately open it, but because they could "collect it" and then open it at a more convenient moment. This is called a Store-Now-Decrypt-Later attack, and it can be done with any vault or cipher whenever they are used in an insecure medium.

## Uncertainty

Uncertainty plays a key role in quantum-resistant cryptosystems, particularly those based on lattice problems like the Shortest Vector Problem (SVP) and Learning With Errors (LWE). These systems introduce intentional information loss through structured noise or approximation, making it computationally infeasible to recover the original data or solve the underlying problems. This approach leverages the complexity of high-dimensional lattices to ensure security against both classical and quantum attacks, forming the foundation of post-quantum cryptographic standards.

Lets talk more about those problems ...

