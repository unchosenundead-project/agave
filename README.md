# Custom Solana Agave Test-Validator: High-Speed Time-Warp Patch

A highly customized build configuration and runtime patch for the Solana Agave test-validator (`solana-test-validator`) engineered to enable hyper-accelerated historical ledger simulations [sports].

## 🕵️‍♂️ The Core Problem: SVM Clock & Blockhash Expiration
By default, the native Solana SVM runtime enforces strict transaction validation boundaries [sports]:
1. **Transaction Expiration**: A transaction is only valid within a moving window of `~150 slots` (~1 minute of real-world time) relative to its embedded `recent_blockhash` [sports].
2. **SysvarClock Lock**: The validator binds its internal time (`Sysvar::Clock`) straight to the physical host’s UNIX timestamp [sports].

If you attempt to simulate 180 days of transaction history sequentially in a loop using standard tools, the validator rejects subsequent blocks with `BlockhashNotFound` or `Transaction Too Old` errors [sports]. Processing half a year of network evolution deterministically in a short window becomes computationally impossible without hacking the core engine runtime [sports].

## ⏱️ The Solution: Hardware-Accelerated Slot Warping
This repository isolates the precise runtime modification required to trick the validator's consensus layer. By unlocking low-level RPC debug abstractions and altering slot step calculations, we force the Solana Virtual Machine to accept massive temporal shifts [sports]:

* **Slot Skipping (`warp-slot`)**: The validator is patched to dynamically skip exactly **216,000 slots per iteration** (the exact equivalent of 24 hours of live mainnet runtime) [sports].
* **Deterministic Clock Manipulation**: Upon receiving the warp trigger, the SVM immediately overrides `Sysvar::Clock` [sports]. The ledger’s internal time jumps 24 hours ahead instantly in a single CPU cycle, completely resetting blockhash expiration counters without dropping existing validator states [sports].

## 💻 How to Use it for Your Simulation Pipeline
Instead of relying on brittle mock objects or waiting months for real-time validation, anchor this customized container directly inside your environment [sports]:

```yaml
services:
  credox-agave:
    image: solana-agave-warped:latest
    command: ["solana-test-validator", "--warp-slot", "216000", "--reset", "--gossip-port", "1024"]
```

This ensures full architectural isolation and 100% deterministic execution of historical blockchain data within milliseconds.

