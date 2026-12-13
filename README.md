# clone-lin-uniswap-v4-lock

Experimental **LIN** clone of Uniswap v4 `Lock` leftover
(uint64-scale `isUnlocked` tstore reentrancy gate).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/libraries/Lock.sol` sha256 `29cd41a53de22514164e638e7bc965ccf4d9f34b455b43a1a15e06a8cb86e7f1` blob `cea38bf7b25c1b98a410f1a60c91c3bcd8713fdc` (BUSL-1.1)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_lock.lin`](src/lin_uniswap_v4_lock.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_lock_c11.c`](test/oracles/uniswap_v4_lock_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_lock_kernel.c`](test/oracles/uniswap_v4_lock_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_lock/` and `make uniswap-v4-lock-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/tload/tstore/bytes32. Not a production Uniswap v4 PoolManager.

Named goldens (uint64-scale leftover of unlock/lock):

| id | inputs | result |
|---|---|---|
| is_unlocked(0) | leftover of cold tload | **0** |
| is_unlocked(1) | leftover of after unlock | **1** |
| set_unlock(0) | leftover of tstore true | **1** |
| set_lock(1) | leftover of tstore false | **0** |
| unlock_enter(0) | leftover of PoolManager.unlock | **1** |
| unlock_enter(1) | leftover of AlreadyUnlocked | **0** |
| require_unlocked(0) | leftover of ManagerLocked | **0** |
| require_unlocked(1) | leftover of onlyWhenUnlocked | **1** |
| unlock_exit(1,0) | leftover of lock after settled | **0** |
| exit_ok(1,2) | leftover of CurrencyNotSettled | **0** |
| WAD / state 2 | leftover of bytes32 | **ok=0** |

Unlocked is a function argument (Solidity uses Yul tload/tstore of keccak slot).
Distinct from NonzeroDeltaCount leftover `lock_ok` which is `count==0`.

## Reproduce proofs (in lin-open)

```
make uniswap-v4-lock-proof
```

## Not claimed

uint256 / bytes32 / tload / tstore / keccak256 / Yul wrapping.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
NonzeroDeltaCount leftover (cloned separately).
