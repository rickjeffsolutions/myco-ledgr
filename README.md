# MycoLedgr Pro
> Spawn batch traceability and contamination incident management for commercial mushroom farms that are absolutely sick of losing entire grows to one bad bag

MycoLedgr Pro tracks every spawn batch from sterilization through pinning, correlates substrate lot numbers with failure rates across multiple flushes, and generates FDA FSMA 204 food traceability records automatically — no consultant required. It catches contamination vectors before they cascade and sends you a brutal post-mortem so you know exactly what killed your grow. This is the software I built because nothing else existed and I was tired of losing money to trichoderma at 2am.

## Features
- Full spawn batch lifecycle tracking from sterilization through fruiting and harvest
- Environmental sensor logging with per-room granularity across up to 144 concurrent grow zones
- Automatic FDA FSMA 204 traceability record generation with zero manual data entry
- Contamination vector correlation engine that cross-references substrate lot numbers with multi-flush failure rates
- Brutal post-mortem reports that tell you exactly where the batch went wrong. No softening.

## Supported Integrations
Trolmaster Hydro-X, InkBird sensors, GrowerIQ, Salesforce, Twilio, MycoTrak API, SpawnSync Pro, FarmOS, VaultBase, NutriLog360, QuickBooks Online, NeuroSync Environmental

## Architecture
MycoLedgr Pro runs as a set of decoupled microservices — an ingestion layer for sensor telemetry, a batch processing core, a compliance record generator, and a reporting engine — all orchestrated behind a single API gateway. Sensor data is written to MongoDB because the flexible schema handles the chaos of real farm environments without fighting you. The contamination correlation engine caches intermediate lot-to-failure mappings in Redis for long-term historical lookups going back seven years. Every service is containerized and the whole thing runs on a single $20 VPS if you configure it right, which I do.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.