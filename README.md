# Midnight Contracts Wizard

A Midnight contracts project with the following smart contracts:

- Tokenization Contract

## Quick Start

```bash
# Compile smart contracts (IMPORTANT!)
compact compile contracts/tokenization/tokenization.compact ./src/managed/tokenization

compact compile contracts/tokenization/TokenizationLibrary.compact ./src/managed/TokenizationLibrary
```

## 🔥 Compiling Smart Contracts

**This is the most important step!** Your `.compact` files need to be compiled before use:

```bash
# Compile each contract individually:
compact compile contracts/tokenization/tokenization.compact ./src/managed/tokenization

compact compile contracts/tokenization/TokenizationLibrary.compact ./src/managed/TokenizationLibrary
```

### What gets generated after compilation:

```
src/managed/
├── tokenization/       # Compiled tokenization contract
│   ├── compiler/                # Compilation artifacts
│   ├── contract/                # Contract bytecode
│   ├── keys/                    # Cryptographic keys
│   └── zkir/                    # ZK proof system files
└── TokenizationLibrary/       # Compiled TokenizationLibrary contract
    ├── compiler/                # Compilation artifacts
    ├── contract/                # Contract bytecode
    ├── keys/                    # Cryptographic keys
    └── zkir/                    # ZK proof system files
```

## What's Included

- **Smart Contracts**: Ready-to-compile `.compact` files in `contracts/`
- **Dependencies**: All necessary Midnight Network packages
- **Build Scripts**: Automated compilation and build process
- **TypeScript**: Full TypeScript support with type definitions
- **Standalone Project**: Includes `.yarnrc.yml` for independent operation

## Available Commands

- `compact compile [source] [output]` - **Compile individual smart contracts**

## Project Structure

```
starlight/
├── contracts/                # Source contract files (.compact)
│   ├── tokenization/tokenization.compact
│   └── tokenization/TokenizationLibrary.compact
├── src/
│   ├── managed/              # Compiled contracts (after compact compile)
│   └── index.ts              # Your application code
└── package.json              # Dependencies and scripts
```

---

<div align="center">
  <p>Powered by <a href="https://meshjs.dev/">MeshJS Team</a></p>
  <p>Built with ❤️ on Midnight Network</p>
</div>
