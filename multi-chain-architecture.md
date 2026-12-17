# Selfonom: multi-chain product and architecture

## Product identity

Selfonom is a multi-chain personal AI agent platform, not an Elysium-only platform.

Primary description:

> Create your own Self-Agent with its own GitHub repository. Powered by Self Intelligence, every Self-Agent comes with its own encrypted wallet, personal vault, and autonomous execution infrastructure across multiple blockchains.

This describes the intended product. Public feature descriptions must separately identify in-development capabilities and must not represent planned network integrations as live.

The requested network registry includes Robinhood Chain, Base, Elysium, Ethereum, BNB Smart Chain, and Solana. Elysium remains included. EVM compatibility is a chain type, not a claim that every EVM network is integrated. A configured public RPC endpoint does not by itself mean its wallet or protocol integrations are active.

## Current implementation and audit

The current product contains a landing page, public agent directory, and GitHub connection/installation flow. There are no implemented AI chat, portfolio, strategy editor, automation, activity, MCP server, wallet/vault, network settings, or blockchain execution screens or endpoints to migrate. Adding claims or fake controls for those screens would not implement them.

The landing page, shared feature components, GitHub setup copy, search/social metadata, and existing documentation were reviewed. The old "Built on Elysium Mainnet" branding and primary-environment wording were replaced. Elysium is retained as a named network, without claiming an existing verified adapter.

## Separate infrastructure responsibilities

1. **Selfonom core infrastructure:** authentication, API, database, monitoring, and usage management.
2. **Self-Agent identity and runtime:** one identity shared by Selfonom and the personal GitHub frontend; reasoning, strategies, and scheduling remain server-side.
3. **Wallet and vault infrastructure:** a personal agent identity may own different network accounts. Derivation, address formats, signing, gas handling, transaction validation, and settlement are chain-specific. Never infer a Solana account or signer from an EVM address.
4. **AI providers:** Selfonom AI Gateway and supported models, or a user-supplied provider and API credentials. AI credentials are not RPC credentials. These provider integrations are planned, not enabled by this update.
5. **Blockchain networks:** explicit backend metadata and per-network RPC configuration. A single RPC endpoint must not be treated as serving all chains.
6. **Protocol integrations:** liquidity, perps, swaps, and bridges each require a verified adapter on the relevant network.
7. **Execution and verification:** permissions, simulation/validation, approval, signing, submission, and settlement must reference the chosen network. A bridge needs verified support for both source and destination plus its route/protocol.

### Managed versus bring-your-own infrastructure

Selfonom-managed infrastructure is designed to include AI Gateway, supported AI models, managed RPC services for individual supported networks, monitoring, and usage controls. Bring-your-own infrastructure is designed to allow custom AI providers, private API credentials, per-network RPC endpoints, and supported-network configuration. Neither mode can bypass missing wallet, network, or protocol adapters. These are architectural requirements, not claims that the provider-management interface already exists.

## Backend network registry

`GET /api/networks` is the public source of network names and capabilities. It returns Robinhood Chain (4663), Base (8453), Elysium (99901, HYPE), Ethereum (1), BNB Smart Chain (56), and Solana (non-EVM); native gas asset and explorer metadata are included where confirmed. It also returns safe RPC configuration/verification status, wallet support, protocol availability, and integration status. Unknown technical metadata is `null`, not fabricated.

RPC URLs and API keys are never returned. The backend resolves per-network configuration (`ROBINHOOD_RPC_URL`, `BASE_RPC_URL`, `ELYSIUM_RPC_URL`, `ETHEREUM_RPC_URL`, `BNB_RPC_URL`, and `SOLANA_RPC_URL`) independently. Public defaults are configured for Robinhood Chain, Base, Elysium, Ethereum, and BNB Smart Chain; environment URLs override those defaults. Solana is left for the user's Helius endpoint. Configuring an endpoint does not implement or verify a chain adapter. No shared catch-all RPC is used.

Statuses:

- **Coming Soon:** the network integration has not been implemented.
- **Unsupported:** an implemented integration lacks required verified metadata, RPC, or wallet capabilities.
- **Available:** the integration, network metadata, RPC configuration, and wallet support are verified; this label does not assert a current live connection.
- **Connected:** all availability checks pass and a live backend RPC connection has been confirmed.

All six requested networks are **Coming Soon**, with no verified protocol capabilities. There is no transaction execution adapter. The frontend displays backend results with loading, explicit failure/retry, empty, and periodically refreshed states; it never falls back to a fake available-network list.

`requireNetworkCapability` is the fail-closed server boundary for future operation handlers. Those handlers must use it and still perform fresh RPC/permission/risk validation before signing. Unrecognized or unimplemented networks and unavailable protocol operations are rejected. No client-provided status flag can enable execution.

## Public agent directory

`GET /api/agents?page=N` returns 15 deployed public agents per page, newest first, and `total`/`totalPages` metadata across the full directory. There is no 25-agent overall cap. Invalid page numbers are rejected. The frontend shows Previous/Next controls only when multiple pages exist and preserves the existing loading, error/retry, and empty states.

## Network metadata sources

- Robinhood Chain mainnet chain ID, ETH gas asset, and Blockscout explorer: https://docs.robinhood.com/chain/connecting
- Base mainnet chain ID, ETH gas asset, and BaseScan explorer: https://docs.base.org/base-chain/quickstart/connecting-to-base
- BNB Smart Chain mainnet chain ID, BNB gas asset, and BscScan explorer: https://docs.bnbchain.org/bnb-smart-chain/developers/wallet-configuration/
- Ethereum mainnet: https://ethereum.org/en/developers/docs/networks/
- Solana clusters and mainnet explorer: https://solana.com/docs/core/clusters and https://explorer.solana.com/

Public EVM RPC endpoints currently configured: Robinhood Chain `https://rpc.mainnet.chain.robinhood.com`, Base `https://mainnet.base.org`, Elysium `https://rpc.elysium.kinetiq.xyz`, Ethereum `https://ethereum-rpc.publicnode.com`, and BNB Smart Chain `https://bsc-dataseed.bnbchain.org`. Each endpoint returned its expected `eth_chainId` during setup. These public endpoints may rate-limit requests and do not imply transaction-history indexing. Solana has no default endpoint; configure `SOLANA_RPC_URL` with the user's Helius endpoint.

Elysium mainnet metadata supplied by the user: chain ID `99901` (`0x1863d`), HYPE gas token (18 decimals), RPC `https://rpc.elysium.kinetiq.xyz`, and explorer `https://elysium.kinetiq.xyz`. The RPC returned `0x1863d` from `eth_chainId`; this does not verify wallet or protocol adapters.

## Rules for future screens

- **AI chat:** research across supported networks; require an actual verified tool before operating. Transaction previews/results show the selected network, never an implicit default chain.
- **Portfolio:** group accounts, balances, assets, and positions by network from registry metadata.
- **Strategies:** allow selection only for verified network/protocol combinations; display each strategy's network.
- **Automation:** show the relevant network(s), and reject unsupported cross-network workflows.
- **Activity:** include actual network, transaction ID, settlement status, and explorer link from verified metadata. Never construct links with an unrelated chain explorer.
- **MCP:** expose only tools backed by implemented adapters; capability availability is network-specific.
- **Settings:** separate AI-provider settings from individual network RPC/wallet settings. Never put provider/RPC credentials in public frontend configuration.

## Wallet and vault wording

**Personal Wallet:** "Your Self-Agent's dedicated encrypted wallet for interacting with supported blockchain networks."

**Personal Vault:** "A dedicated asset management layer for your Self-Agent, designed to support secure onchain operations across supported networks."

These descriptions must not imply shared addresses, universal signing, or an already deployed multi-chain vault.

## Verification

- `pnpm --filter @workspace/api-server run test:networks`
- `pnpm --filter @workspace/api-server run test:agents`
- `pnpm run typecheck`
- Fetch `/api/networks` and confirm no private endpoints/credentials are exposed and planned networks remain unavailable for execution.
