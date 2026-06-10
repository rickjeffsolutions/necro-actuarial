# NecroActuarial
> Pre-need funeral pricing so accurate it's almost suspicious

NecroActuarial is a pricing engine for funeral homes that finally brings actuarial rigor to pre-need contract sales. It models mortality at the zip-code level using real CDC WONDER data, chronic disease indices, and elevation heuristics to build curves nobody else in the industry has even thought to build. Funeral directors have been guessing on pricing for a hundred years — that ends now.

## Features
- Hyperlocal mortality modeling using zip-level chronic disease burden and terrain elevation data
- Casket commodity futures integration tracking 14 material indices across 6 global exchanges
- Cemetery land capacity arbitrage engine that factors parcel scarcity into long-horizon pricing
- CDC WONDER API ingestion with automated refresh and delta-curve recalibration
- Pre-need contract stress testing against 20- and 30-year mortality scenarios. Stress-tested against real blowups.

## Supported Integrations
CDC WONDER, SSDI Death Master File, Passare, FrontRunner Professional, Stripe, CasketExchange API, MortalytiQ, TerraParcel, Salesforce Financial Services Cloud, ZipMortality Index, ElevationIQ, FuneralBridge Connect

## Architecture
NecroActuarial is built as a set of loosely coupled microservices — ingestion, modeling, pricing, and contract generation each run independently and communicate over an internal event bus. The mortality modeling core is written in Python with NumPy and SciPy; the pricing API is a FastAPI service that can quote a contract in under 80ms at p99. All contract and pricing data is persisted in MongoDB, which handles the transaction volume and document flexibility this kind of deeply nested actuarial data demands. Redis holds the full historical mortality curve cache — every zip code, every vintage — because fast reads on that data are non-negotiable.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.