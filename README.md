# GenLayer AI-Native DAO Governance Guardrails

An intelligent, decentralized compliance framework built on GenLayer that intercepts human-readable DAO proposals and subjects them to automated legal, financial, and charter screening before moving them to a token vote.

By leveraging GenLayer's Optimistic Democracy Consensus (ODC), this project converts qualitative, subjective text evaluation into safe, deterministic execution blocks on-chain.

---

## 🚀 Live on GenLayer Studio

This contract is deployed and accessible via the GenLayer Studio developer environment. You can load it, audit its state, or execute simulated interactions natively.

* Import Contract Address: 0xc50c0670E6EE460aae516fdBeC9D7F2aA3Bde496
* Direct Studio Link: [Open in GenLayer Studio](https://studio.genlayer.com/?import-contract=0xc50c0670E6EE460aae516fdBeC9D7F2aA3Bde496)

---

## 🧠 Core Architecture & Mechanisms

Unlike standard EVM-based smart contracts that require absolute binary inputs, this contract processes subjective parameters (unstructured English prose) natively by combining LLM validators with the Equivalence Principle.

### 1. Web Data Injection (gl.nondet.web.render)
The contract avoids rigid oracle architectures by fetching the official legal frameworks and charter rules dynamically directly from a decentralized web source (IPFS/URL) upon execution.

### 2. Multi-Vector Evaluation Matrix (gl.nondet.exec_prompt)
The raw text proposal is dynamically processed alongside the pulled charter rules through a highly defensive, structured system prompt. AI nodes analyze the proposal across four key areas:
* Legal & Regulatory Compliance: Flagging potential securities violations or civil liabilities.
* Treasury & Asset Protection: Detecting governance "whale exploits" and unexpected wallet drains.
* Charter Alignment: Catching structural rule bypasses.
* Feasibility & Clarity: Parsing intentionally deceptive or vague instructions.

### 3. Consensus Filtering (gl.eq_principle.strict_eq)
To protect against individual LLM hallucinations or differing output styles, the entire logic block returns a string response. GenLayer's independent validator network must achieve character-for-character consensus on the resulting JSON format before the script updates state variables.

---

## 🛠 Repository Layout

```text
├── contracts/
│   └── dao_guardrail.py    # Python Intelligent Contract script
├── package.json            # Toolchain configurations and shortcuts
└── README.md               # Documentation
