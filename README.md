# Hello, I'm Will Ridge (a.k.a. Cooki)
**Senior Protocol Engineer | Researcher | Smart Contract Architect**

As a former **Engineering Team Lead at Wonderland**, I have worked alongside top-tier Web3 protocols including **Synthetix**, **Bitcorn**, and **Clearpool Finance**. I pride myself on architecting secure and gas-optimized EVM primitives using **Foundry**, with a focus on cross-chain infrastructure, multi-factored testing, and protocol security.

I also hold advanced degrees in **Philosophy, Economics, and Mathematics**. This academic background gives me a distinct edge in protocol design, combining formal logic, incentive modeling, and rigorous technical execution.

## Featured Projects

### [Cross-Chain Governance](https://github.com/0xCooki/Cross-Chain-Governance)

A multi-chain governance system that locks liquid ERC20 tokens on Ethereum and mints non-transferable voting power on Arbitrum One. The contracts leverage the **Arbitrum bridge architecture** (retryable tickets and L2→L1 Outbox verification), and **OpenZeppelin primitives** (e.g. Governor, ERC20Votes, and UUPS proxies).

**Highlights**
* **Native L1 ↔ L2 authentication**: inbound calls use `applyL1ToL2Alias` validation, and outbound releases are verified via `l2ToL1Sender` from the Outbox.
* **Non-transferable governance**: Governance power minting/burning is gated to the Governor, with custom proposal guardrails blocking inflationary governance exploits.
* **Upgradeable by design**: UUPS proxies with ERC-7201 namespaced storage across all contracts.
* **Test surface**: Foundry unit, integration, and invariant/fuzz testing suites. Also includes CI for tests, coverage, and NatSpec.

[Repository](https://github.com/0xCooki/Cross-Chain-Governance) · [Architecture & Flows](https://github.com/0xCooki/Cross-Chain-Governance#cross-chain-flows) · [CI](https://github.com/0xCooki/Cross-Chain-Governance/actions)

## Links
* LinkedIn: [William Ridge](https://www.linkedin.com/in/william-r-137648306/)

* Interactive CV: [0xcooki.github.io](https://0xcooki.github.io/)

* Wonderland Github: [Cooki0x](https://github.com/Cooki0x)

* PhD Thesis: [On The Evolution, Ontology, and Design of Retail Central Bank Digital Currencies](https://minerva-access.unimelb.edu.au/items/80934062-ba89-4481-a2d4-189bbd047ce5)

* Masters Thesis: [Sacred Values and Collective Action Problems](https://bridges.monash.edu/articles/thesis/Sacred_Values_and_Collective_Action_Problems/13017722?file=24824243)
