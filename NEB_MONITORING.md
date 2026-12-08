# Monitor NEB mining on AethelBlock

We operate AethelBlock, offering Neural Engine Byte (NEBHash v2) in PPLNS and SOLO. This guide helps miners and dashboard developers verify worker progress and interpret the public API.

## Connection card

| Mode | Endpoint | Public API ID |
| --- | --- | --- |
| PPLNS | `stratum+tcp://neb-pool.aethelblock.com:3084` | `neb-pplns` |
| SOLO | `stratum+tcp://neb-solo.aethelblock.com:3085` | `neb-solo` |

Pool fee: **1%**. Minimum payout: **0.1 NEB**. Hourly automatic payout checks apply to eligible mature balances.

[NEB setup, workers, blocks and payments](https://aethelblock.com/neb/?lang=en)

## Verify one worker

1. Choose the mode and its matching endpoint.
2. Follow the current miner instructions on the NEB page with your receiving address and a unique worker name.
3. Check accepted shares in the miner log. A connection alone does not establish that work is accepted.
4. Open your receiving address in the selected dashboard and check the worker activity.
5. Inspect block status and mature payable balances separately. Accepted shares are not a payment confirmation.

## Public API field guide

Endpoint: https://aethelblock.com/api/pools

The response contains a `pools` array. Select records by ID, not array position.

| Field | Interpretation |
| --- | --- |
| `coin.algorithm` | Algorithm for this coin |
| `stratum` | Endpoint for this particular mode |
| `poolFeePercent` | Pool fee percentage |
| `paymentProcessing.minimumPayment` | Payout threshold |
| `paymentProcessing.enabled` | Whether payment processing is enabled |
| `paymentProcessing.schedule` | Processing schedule, not a per-worker payment guarantee |
| `miningReady` | Mining readiness, separate from payments |
| `poolStats.connectedWorkers` | Reported connected worker count |
| `poolStats.totalBlocks` | Recorded block count, not expected future rewards |
| `recentBlocks[].status` | Status of each recorded block |
| `updated_at` | Record timestamp for freshness checks |

Validate that `pools` is an array, that both requested IDs exist, and that numeric fields are finite before displaying them. Missing data should be displayed as unavailable rather than converted to zero. A successful HTTP response can still contain stale data: parse `updated_at` and choose a freshness threshold suitable for your application. Handle timeouts and HTTP errors separately.

If displaying hashrate, preserve the unit and estimated-value flags supplied by the response. Do not equate reported hashrate with a guaranteed reward rate. PPLNS shares eligible pool block rewards; SOLO rewards depend on blocks found by the miner.

## Connection help

Contact soporte@aethelblock.com with your operating system, miner version, selected mode and error text. A public receiving address can help locate a worker; no seed or private key is needed.

## Other AethelBlock coins

NEMB, NEXC, GAEL, PRL, QTC (Quantus), ETC, BTC, XMR, BEAM, RVN, XNA, ERG, ZANO, AE and ALPH.

[All coin guides](https://aethelblock.com/)

Prepared with AI assistance by the AethelBlock team. Connection settings and field names checked on 8 December 2026. Consult the live website for current values.
