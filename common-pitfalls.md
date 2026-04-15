# Common Deployment Pitfalls

Things I've seen go wrong in real protocol deployments. Each of these has caused at least one incident.

## Access control

**Deployer retains admin**
Most common issue. Team deploys, forgets to transfer admin to multisig/timelock. Deployer EOA stays as admin for weeks or months. One compromised key = protocol drained.

**Single-sig admin on mainnet**
No excuse for this in 2026. If admin is an EOA (not a multisig), flag it immediately.

**Same address for admin and guardian**
Admin and guardian should be separate entities. Guardian is the emergency brake — it needs to be independent from the admin that might be compromised.

## Proxy upgrades

**No timelock on upgrades**
Upgrade should go through timelock (24-72h delay minimum). Without it, a compromised admin can swap implementation instantly and drain everything.

**Uninitialized implementation**
If the implementation contract behind a proxy hasn't had `initialize()` called, anyone can call it and potentially take ownership.

**Storage collision after upgrade**
New implementation changes storage layout → existing storage gets misinterpreted → funds at risk. Always run storage layout comparison before upgrading.

## Oracle configuration

**No staleness check**
Oracle returns a price from 6 hours ago. Protocol treats it as current. Price has moved 30%. Liquidations happen at wrong prices.

**Single oracle source**
If the one oracle goes down or gets manipulated, no fallback. Protocol either freezes or gets exploited.

## Multi-chain

**Copy-paste addresses across chains**
Team deploys to Arbitrum using Ethereum admin addresses. Admin on Arbitrum is a different address than on Ethereum but they used the mainnet one. Now nobody controls the Arbitrum deployment.

**Missing oracle feeds on new chain**
Protocol deploys to new L2. Not all Chainlink feeds exist there yet. Protocol launches with missing or stale feeds.

## Governance

**Timelock bypass**
Some protocols have an "emergency" path that skips timelock. If this path is too permissive, it defeats the purpose of the timelock entirely.

**Proposal simulation not matching execution**
Team simulates proposal on fork, looks good. Executes on mainnet. State has changed between simulation and execution. Different outcome.
