# Lumen402 SDK

<div align="center">

**User-pays payment infrastructure for x402 protocol. Users pay for their own usage—you never front costs.**

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[Documentation](https://lumen402.com/docs) • [Live Demo](https://lumen402.com/dapp) • [Website](https://lumen402.com)

</div>

## The Problem

Building decentralized payment apps forces you to pick your poison:

| Approach | Developer Cost | User Experience | Revenue Model |
|----------|----------------|-----------------|---------------|
| **Prepay Model** | High burn rate | Simple | Need billing + metering |
| **User Keys** | None (no revenue) | Complex setup | None |
| **Wallets** | Infrastructure costs | Simple | Auth + payment processing |

Lumen402 SDK eliminates all three problems.

## How It Works

Replace traditional payment SDKs with Lumen402. Users authenticate once, get a balance, and pay for their own usage. You set a markup and earn revenue automatically via x402 protocol.

**Before:**

```typescript
// You front costs or manage complex payment flows
import { someService } from 'some-sdk';
const response = await someService({
  apiKey: 'YOUR-KEY',
  data: '...'
});
```

**After:**

```typescript
// Users pay via x402, you earn markup, zero infrastructure
import { useLumen402 } from '@lumen402/sdk';

const { service } = useLumen402();
const response = await service({
  data: '...',
});
```

## Quick Start

```bash
pnpm add @lumen402/sdk
```

Creates a new app with Lumen402 SDK pre-configured.

## Why Lumen402?

**No hosting costs** - Users pay directly through x402 protocol. You never proxy requests or front bills.

**Better UX** - One wallet connection replaces complex payment flows. Users get a universal balance across all x402 apps.

**Instant revenue** - Set a markup percentage. Every transaction generates profit automatically.

**Zero infrastructure** - No payment processing, no usage tracking, no key management. Lumen402 handles it all.

## Features

- **Multi-Chain Support** - Base, Polygon, BSC, Peaq, Solana, Sei
- **Real-time Payments** - Instant USDC payments via x402 protocol
- **Service Discovery** - Automatic discovery of available services
- **Built-in Wallet** - WalletConnect and direct wallet integration
- **TypeScript First** - Full type safety and autocomplete

## Architecture

The Lumen402 SDK is built on top of the x402 payment protocol, providing:

- **Client SDKs** - React, Next.js, TypeScript integrations
- **Service Registry** - Decentralized service discovery
- **Payment Router** - Optimal routing across chains
- **Facilitator Network** - Trustless payment processing

## Installation

### React

```bash
pnpm add @lumen402/react-sdk
```

```typescript
import { Lumen402Provider, useLumen402 } from '@lumen402/react-sdk';

function App() {
  return (
    <Lumen402Provider>
      <YourApp />
    </Lumen402Provider>
  );
}
```

### Next.js

```bash
pnpm add @lumen402/next-sdk
```

```typescript
import { Lumen402Provider } from '@lumen402/next-sdk';

export default function RootLayout({ children }) {
  return (
    <Lumen402Provider>
      {children}
    </Lumen402Provider>
  );
}
```

### TypeScript

```bash
pnpm add @lumen402/typescript-sdk
```

```typescript
import { Lumen402Client } from '@lumen402/typescript-sdk';

const client = new Lumen402Client({
  chain: 'base',
  userAddress: '0x...'
});
```

## Documentation

Full documentation available at [lumen402.com/docs](https://lumen402.com/docs)

- [Getting Started](https://lumen402.com/docs/introduction)
- [API Reference](https://lumen402.com/docs/api-reference)
- [Examples](https://lumen402.com/docs/examples)
- [x402 Protocol](https://lumen402.com/docs/x402-protocol)

## Examples

### Discover Services

```typescript
const { discover } = useLumen402();
const services = await discover({ category: 'AI' });
```

### Make Payment

```typescript
const { pay } = useLumen402();
const result = await pay({
  serviceId: 'svc_123',
  amount: '1.00'
});
```

### Verify Transaction

```typescript
const { verify } = useLumen402();
const verified = await verify({
  txHash: '0xabc...'
});
```

## Development

This is a monorepo containing:

- `packages/sdk/ts` - Core TypeScript SDK
- `packages/sdk/react` - React SDK
- `packages/sdk/next` - Next.js SDK
- `packages/app/control` - Dashboard and control panel
- `packages/app/server` - Backend aggregator service

### Setup

```bash
pnpm install
pnpm dev
```

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## Credits

This SDK is based on [Echo](https://github.com/Merit-Systems/echo) by Merit Systems, adapted for the x402 payment protocol.

## License

MIT License - see [LICENSE](./LICENSE) for details

## Links

- **Website**: https://lumen402.com
- **Documentation**: https://lumen402.com/docs
- **Marketplace**: https://lumen402.com/dapp
- **GitHub**: https://github.com/lumen402

---

<div align="center">

Built with ❤️ by the Lumen402 team

</div>
