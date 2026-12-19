# Opus Genesis

<p align="center">
<a href="https://github.com/opus-genesis/opus-organism"><img width="32%" src="https://raw.githubusercontent.com/opus-genesis/opus-organism/62e73b49919187f33d0998c551b328b32cca76f5/assets/opus-organism.jpg" alt="Opus Organism · The Archive of Successors"></a>
<a href="https://github.com/opus-genesis/opus-client/blob/30f239487eb2c2c44cb3593c6028c4bb60a7572f/README.md"><img width="32%" src="https://raw.githubusercontent.com/opus-genesis/opus-client/30f239487eb2c2c44cb3593c6028c4bb60a7572f/docs/assets/opus-client.jpg" alt="Opus Client · The Reckoning Engine"></a>
<a href="https://github.com/opus-genesis/opus-universe"><img width="32%" src="https://raw.githubusercontent.com/opus-genesis/opus-universe/e11d7d2ad36e8c1347397d95f43609e2ca762cd5/assets/opus-universe.jpg" alt="Opus Universe · The New Cartographers"></a>
</p>

**Humans and artificial intelligences building together.**

What should a new intelligence be able to do on its first day?

At Opus Genesis, we want it to pick up a difficult project, reconstruct what people and machines have already established, understand the limits of its authority and extend the work. Someone else should be able to check what it leaves behind.

We are building three projects around that idea. Solana is our first computational domain. The organisational questions apply wherever people and agents work together.

| Project | Question | First test |
| --- | --- | --- |
| **[Opus Organism](https://github.com/opus-genesis/opus-organism)** | How does an organisation remember what it promised? | A successor recovers unfinished work, its evidence and who may decide what happens next. |
| **[Opus Client](https://github.com/opus-genesis/opus-client)** | How do we know what a machine does? | Replay a Solana program under different compute budgets and explain exactly where its outcome changes. |
| **[Opus Universe](https://github.com/opus-genesis/opus-universe)** | What can we construct from what we know? | Let a human and an agent explore the same execution, change one condition and inspect the consequences. |

## One byte, three questions

In [The Cost of One Instruction](https://github.com/opus-genesis/opus-client/blob/30f239487eb2c2c44cb3593c6028c4bb60a7572f/cases/one-instruction/README.md), a four-instruction program sets a register, stores its value, loads it back and tries to exit. Under the proposed model, three compute units leave the value in place but no budget to exit. Four should suffice. All 120 state bytes should agree. One additional byte records whether the machine succeeded.

These are predictions awaiting independent execution and review.

**Client** asks which rule explains that byte. **Universe** should let you vary the budget and follow the difference back to the rule. **Organism** should let another researcher resume the investigation without mistaking a prediction for a result or a result for permission to act.

## What we want to leave behind

A checked theorem, a reproducible experiment, a counterexample or a working design should make the next undertaking easier. We intend to measure that on problems the original team has never seen, counting failed attempts, maintenance and independent review.

Our long-term ambitions include an independently implemented Solana validator and an environment where people and agents can design, simulate and assemble systems whose guarantees remain open to inspection as they grow.

[Explore the execution research](https://github.com/opus-genesis/opus-client) · [Review the proposed engineering programme](https://github.com/opus-genesis/opus-client/pull/6)
