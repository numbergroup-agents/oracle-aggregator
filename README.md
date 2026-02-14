# Oracle Aggregator - Tier 2 Specification

## Overview
A unified middleware layer that aggregates price and data feeds from multiple oracle providers (Chainlink, Pyth, Band, DIA, Tellor, API3, RedStone, UMA) and produces a "weighted truth" for dApps. Combines multi-source redundancy with configurable aggregation strategies, giving developers manipulation-resistant, high-confidence data without vendor lock-in.

## Core Concept
Every DeFi protocol needs oracles, but relying on a single source creates systemic risk. Oracle Aggregator solves this by pulling from all major providers simultaneously, applying configurable weighting algorithms, and outputting a single, high-confidence value with transparency into how it was derived. When sources disagree, you'll know. When one goes stale, you're protected. One integration, all oracles.

_"One truth to rule them all."_

## Technical Architecture

### Smart Contracts (Solidity/Base)
- **AggregatorCore.sol**: Main aggregation engine, multi-source fetch, weighted output
- **SourceRegistry.sol**: Oracle source configuration, weights, health tracking
- **StrategyManager.sol**: Aggregation strategy selection (median, TWAP, VWAP, trimmed mean)
- **DeviationDetector.sol**: Outlier flagging, source disagreement alerts
- **StalenessGuard.sol**: Auto-exclude stale feeds, configurable freshness windows
- **OracleToken.sol**: $ORACLE ERC-20 for staking, governance, and data fees
- **ProviderStaking.sol**: Oracle sources stake to back their feeds, slashing for bad data
- **ConsumerRegistry.sol**: dApp registration, tier access, priority updates
- **ConfidenceScorer.sol**: Calculates confidence % based on source agreement

### Frontend (Next.js + React)
- Real-time dashboard comparing all sources side-by-side
- Deviation heatmaps showing when sources disagree
- Feed browser with historical accuracy and uptime stats
- Custom aggregation strategy builder
- Consumer dashboard for dApp developers
- Alerting configuration interface

### Backend Services
- Multi-chain oracle fetcher (EVM, Solana, Cosmos feeds)
- Historical data indexer (query any price at any past timestamp)
- Deviation event logger
- Staleness monitor with sub-second detection
- Webhook/push alerting system
- Analytics engine for accuracy tracking

## Token Economics ($ORACLE)

### Supply & Distribution
- **Total Supply**: 100,000,000 $ORACLE
- **Initial Liquidity**: 15% (15M)
- **Provider Incentives**: 25% (25M) — rewards for accurate data provision
- **Consumer Staking Rewards**: 20% (20M) — rebates for active consumers
- **Team & Development**: 15% (15M) — 1-year cliff, 3-year vest
- **Treasury/DAO**: 15% (15M)
- **Launch Airdrop**: 10% (10M) — to existing oracle users, DeFi protocols

### Utility
- **Data Fees**: Consumers pay $ORACLE for premium feed access
- **Provider Staking**: Oracle sources stake to participate, earn fees, face slashing
- **Consumer Staking**: dApps stake for priority updates, lower fees, custom strategies
- **Governance**: Vote on source weights, new integrations, fee structures
- **Confidence Boost**: Higher stakes = higher priority in aggregation

### Sink Mechanisms
- Provider slashing for bad/stale data (burned)
- Data fee burns (30% of fees)
- Premium strategy creation fees
- Priority queue fees for time-sensitive data
- Historical data query fees

## Data Architecture

### Supported Sources

| Provider | Type | Chains | Specialty |
|----------|------|--------|-----------|
| Chainlink | Decentralized | EVM, Solana | Most feeds, highest reliability |
| Pyth | Low-latency | EVM, Solana | Sub-second updates, trading |
| Band Protocol | Cross-chain | Cosmos, EVM | IBC-native, custom feeds |
| DIA | Open-source | Multi-chain | Transparent methodology |
| Tellor | Dispute-based | EVM | Dispute resolution built-in |
| API3 | First-party | EVM | Direct from data sources |
| RedStone | Modular | EVM | Custom data packages |
| UMA | Optimistic | EVM | Long-tail assets, disputes |

### Feed Categories

| Category | Examples | Update Frequency | Sources Required |
|----------|----------|------------------|------------------|
| Crypto Majors | BTC, ETH, SOL | 1 block | 5+ sources |
| Crypto Alts | Mid-cap tokens | 1-5 min | 3+ sources |
| Forex | EUR/USD, GBP/USD | 1 min | 4+ sources |
| Commodities | Gold, Oil, Silver | 5 min | 3+ sources |
| RWA Indices | Real estate, stocks | 15 min | 3+ sources |
| Custom | Protocol-specific | Configurable | 2+ sources |

### Aggregation Strategies

| Strategy | Description | Best For | Gas Cost |
|----------|-------------|----------|----------|
| Median | Middle value of all sources | General use, manipulation-resistant | Low |
| TWAP | Time-weighted average price | DEX pricing, less volatility | Medium |
| VWAP | Volume-weighted average | Large trades, fair execution | Medium |
| Trimmed Mean | Exclude outliers, average rest | High-stakes, balanced | Medium |
| Stake-Weighted | Weight by provider stake | Skin-in-the-game | Low |
| Confidence-Weighted | Weight by historical accuracy | Precision-critical | High |
| Fastest-First | Use first responder, verify with others | Low-latency trading | Low |

## Confidence & Deviation System

### Confidence Scoring

| Agreement Level | Confidence % | Interpretation |
|-----------------|--------------|----------------|
| All sources within 0.1% | 99%+ | Unanimous consensus |
| All sources within 0.5% | 95-99% | High confidence |
| All sources within 1% | 90-95% | Normal confidence |
| 1 outlier > 1% deviation | 75-90% | Flagged, investigate |
| Multiple outliers | 50-75% | Low confidence, caution |
| Sources disagree > 5% | <50% | Critical deviation, may pause |

### Deviation Events
- **Yellow Alert**: Single source > 1% deviation from median
- **Orange Alert**: Multiple sources > 2% deviation
- **Red Alert**: Majority sources disagree > 5%
- **Emergency Pause**: Circuit breaker triggered, manual review required

### Staleness Protection

| Feed Type | Staleness Threshold | Action |
|-----------|---------------------|--------|
| Crypto Major | 60 seconds | Auto-exclude, use remaining |
| Crypto Alt | 5 minutes | Warn, downweight |
| Forex/Commodity | 15 minutes | Warn, downweight |
| Custom | Configurable | User-defined |

## Consumer Tiers

| Tier | Stake Required | Benefits |
|------|----------------|----------|
| Basic | 0 $ORACLE | Standard feeds, 5-min delay, median only |
| Builder | 10,000 $ORACLE | All feeds, 1-min delay, 3 strategies |
| Pro | 50,000 $ORACLE | Priority updates, all strategies, custom weights |
| Enterprise | 250,000 $ORACLE | Dedicated nodes, SLA, custom feeds, webhooks |
| Partner | 1,000,000 $ORACLE | White-label, revenue share, governance power |

## Provider Mechanics

### Registration
1. Provider stakes minimum 100,000 $ORACLE
2. Connects feed endpoints, proves data authenticity
3. Initial 30-day probation period (reduced weight)
4. Full weight after accuracy verification

### Rewards & Slashing
- **Accurate Data**: Earn share of consumer fees (proportional to usage)
- **Staleness**: 1% stake slashed per hour of staleness
- **Deviation**: 5% stake slashed if provably wrong (post-settlement)
- **Manipulation**: 100% stake slashed + ban for proven manipulation

### Accuracy Tracking
- Rolling 30-day accuracy score
- Comparison against final settlement prices
- Uptime percentage
- Deviation frequency from consensus

## Developer SDK

### Integration Examples

```solidity
// Solidity - One-line integration
import {IOracleAggregator} from "@oracle-agg/contracts";

uint256 price = IOracleAggregator(AGG_ADDRESS).getPrice("ETH/USD");
uint256 confidence = IOracleAggregator(AGG_ADDRESS).getConfidence("ETH/USD");
```

```typescript
// TypeScript SDK
import { OracleAggregator } from '@oracle-agg/sdk';

const oracle = new OracleAggregator({ apiKey: 'xxx' });
const { price, confidence, sources } = await oracle.getPrice('ETH/USD');
```

```rust
// Rust SDK
use oracle_aggregator::Client;

let client = Client::new(api_key);
let price = client.get_price("ETH/USD").await?;
```

### SDK Features
- Multi-chain support (EVM, Solana, Cosmos)
- TypeScript, Rust, Python, Solidity libraries
- WebSocket streaming for real-time updates
- Historical data queries
- Custom aggregation strategy builder

## Dashboard & Tools

### Real-Time Comparison
- All 8 sources displayed side-by-side
- Live deviation highlighting
- Staleness indicators per source
- Historical agreement charts

### Analytics
- Source accuracy leaderboard
- Deviation event history
- Consumer usage metrics
- Fee/reward distribution

### Alerting System
- Webhook notifications
- Telegram/Discord bots
- Email alerts
- Custom threshold configuration

## Governance

### DAO Powers
- Add/remove oracle sources
- Adjust source weights
- Set slashing parameters
- Approve new feed categories
- Treasury spending
- Fee structure changes

### Voting
- 1 $ORACLE = 1 vote
- 7-day voting periods
- 10% quorum required
- 66% majority for standard proposals
- 80% majority for source removal

## Security Considerations

### Flash Loan Protection
- Multi-block confirmation for high-value queries
- TWAP fallback during volatility
- Configurable confirmation depth

### Circuit Breakers
- Auto-pause on extreme deviation
- Manual override for emergencies
- Gradual re-enabling with monitoring

### Audit Requirements
- All contracts audited by 2+ firms
- Bug bounty program (up to $500K)
- Formal verification for core aggregation logic

## Roadmap

### Phase 1: Foundation (Months 1-3)
- Core aggregation contracts
- 3 initial sources (Chainlink, Pyth, DIA)
- Basic dashboard
- $ORACLE token launch

### Phase 2: Expansion (Months 4-6)
- All 8 sources integrated
- Full SDK release
- Consumer staking live
- Mobile dashboard

### Phase 3: Advanced (Months 7-12)
- Cross-chain aggregation
- Custom feed creation
- Enterprise tier
- Governance live
- Partner program

## Metrics for Success
- 50+ consumer protocols integrated (Year 1)
- 99.9% uptime across all feeds
- $10M+ TVL in provider/consumer stakes
- <100ms additional latency vs direct oracle calls
- 0 manipulation incidents

---

*"Why trust one oracle when you can trust them all?"*
