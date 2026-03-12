# defi-audit-checklist

Personal checklist I use when reviewing DeFi protocol deployments. Focused on operational security — the stuff between "code is audited" and "protocol is safe."

Not a smart contract audit checklist. This is about deployment, configuration, and operational risks that auditors often skip.

## Pre-deployment

- [ ] Deployer key is not an EOA used for anything else
- [ ] Deployer key is not in .env committed to git
- [ ] Constructor args match audit report parameters
- [ ] Proxy admin is set to governance/multisig, not deployer
- [ ] Implementation is verified on block explorer
- [ ] All access control roles assigned to correct addresses
- [ ] Timelock delay is non-zero and matches spec

## Proxy setup

- [ ] ERC-1967 slots are correctly populated
- [ ] Admin slot points to ProxyAdmin or governance, not deployer EOA
- [ ] Implementation has no selfdestruct
- [ ] No storage collision between proxy and implementation
- [ ] Initializer has been called (and can't be called again)
- [ ] UUPS: `_authorizeUpgrade` has proper access control

## Multi-chain deployment

- [ ] Same bytecode deployed on all chains (verify init code hash)
- [ ] Chain-specific parameters adjusted (gas, block time, token addresses)
- [ ] Oracle feeds exist and are active on each chain
- [ ] Admin/governance addresses are correct per chain (not copy-paste from mainnet)
- [ ] Bridge/cross-chain messaging addresses verified

## Access control

- [ ] List all privileged roles and their holders
- [ ] No single EOA has unilateral control over user funds
- [ ] Multisig threshold is >= 3/5
- [ ] Timelock on critical operations (upgrade, parameter changes)
- [ ] Emergency pause exists with guardian key
- [ ] Guardian != admin (separation of concerns)
- [ ] pendingOwner pattern used (2-step transfer)

## Oracle configuration

- [ ] Price feeds are from reputable sources (Chainlink, Pyth, Redstone)
- [ ] Staleness checks configured
- [ ] Fallback oracle set
- [ ] No single oracle can be manipulated to drain protocol

## Post-deployment

- [ ] Deployer key privileges revoked
- [ ] All contracts verified on block explorer
- [ ] Monitoring set up for admin actions
- [ ] Incident response plan documented
- [ ] First governance proposal tested end-to-end
- [ ] Parameter snapshot taken as baseline

## Governance proposal verification

- [ ] Proposal calldata decoded and matches description
- [ ] Simulation executed on fork
- [ ] Post-execution state matches expected changes
- [ ] No unexpected side effects (storage changes outside scope)
- [ ] Timelock delay observed

## Red flags

- Single EOA as admin/owner on mainnet
- No timelock on upgrades
- Deployer still has admin role weeks after launch
- Implementation not verified
- Different admin addresses across chains with no explanation
- Proxy admin and protocol admin are the same address
- Zero-delay timelock

## Tools

- [protoscan](https://github.com/TODO/protoscan) — protocol state snapshots and diffs
- [proxy-inspect](https://github.com/TODO/proxy-inspect) — quick ERC-1967 proxy slot reader
- `cast admin <proxy>` — Foundry built-in proxy admin check
- `cast implementation <proxy>` — Foundry implementation slot check

## License

MIT
