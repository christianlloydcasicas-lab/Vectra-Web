# Vectra (NU / ν) — Web Portal & Cross-Chain Proof Explorer

Official frontend portal, developer documentation, and Subtensor EVM proof explorer for **Vectra (`NU / ν`)** — a decentralized multi-chain state and payment-proof oracle subnet on Bittensor.

* **Live Portal:** https://christianlloydcasicas-lab.github.io/Vectra-Web/
* **Core Subnet Repository:** https://github.com/christianlloydcasicas-lab/Vectra-Subnet
* **Bittensor Testnet Subnet:** `NetUID 759` (Commit-Reveal Weights Enabled)
* **Subtensor EVM Oracle (Chain 945):** `0x927059ADb4F644767F3b0e01B0F4f477F15be8fd`
* **Subtensor EVM RPC:** `https://test.chain.opentensor.ai`

---

## Portal Structure

* **About:** Protocol overview, live telemetry (`NetUID 759`, `Chain 945 → 964`), one-click contract/RPC copy utilities, and coverage across 7 EVM networks (Base, Ethereum, Arbitrum, Optimism, Avalanche, Polygon, and BNB Chain).
* **Mechanism:** Deterministic validator scoring formula ($S_i$) with latency competition ($L_{\max} = 10.0\text{s}$), anti-Sybil rank decay ($\alpha = 0.5$), and adversarial threat mitigations.
* **Docs:** Solidity integration guide for `IVectraOracle` (`consumeProof` / `getProof`) and quickstart commands for running a Vectra miner or validator node.
* **Explore:** On-chain settlement ledger displaying all 7 verified cross-chain source transaction hashes (`SrcTx`) and Subtensor EVM settlement hashes (`SettleTx`).

---

## Local Development

Zero external build tools or dependencies are required:

```bash
git clone https://github.com/christianlloydcasicas-lab/Vectra-Web.git
cd Vectra-Web
python3 -m http.server 8080
```
