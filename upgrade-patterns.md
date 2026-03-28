# Proxy Upgrade Patterns — Quick Reference

Notes on the common patterns I keep running into during reviews. Not exhaustive, just the ones that matter most for operational safety.

## Transparent Proxy (TPP)

```
Caller is admin  → call hits ProxyAdmin
Caller is anyone → call delegated to implementation
```

- Admin cannot call implementation functions (prevents function selector clash)
- ProxyAdmin is a separate contract, NOT an EOA
- If ProxyAdmin is an EOA → red flag

## UUPS

```
upgrade logic lives in the implementation, not the proxy
```

- `_authorizeUpgrade()` must have access control
- If implementation has no `_authorizeUpgrade` → anyone can upgrade → critical
- If implementation can be `selfdestruct`ed → proxy becomes bricked
- Newer OZ versions removed selfdestruct risk but check older deployments

## Beacon

```
multiple proxies share one beacon
beacon points to one implementation
upgrade beacon → all proxies upgrade at once
```

- Efficient for factory patterns (many instances, one upgrade)
- Beacon owner is god — controls all proxies at once
- Check: who owns the beacon?

## Diamond (EIP-2535)

```
one proxy, multiple implementation contracts (facets)
diamondCut() adds/removes/replaces facets
```

- Most complex pattern
- Storage collision risk between facets
- diamondCut owner has full control
- Rarely used in mainnet DeFi (too complex for most teams)

## What to check on any proxy

1. Who is the admin/owner?
2. Is there a timelock on upgrades?
3. Can the implementation selfdestruct?
4. Is the initializer protected from re-initialization?
5. Storage layout compatibility between versions?
6. Are there any storage gaps (`uint256[50] private __gap`)?
