# Kosh - Web Based Wallet

**Kosh** is a modern, secure, and user-friendly web-based crypto wallet generator and manager. It provides a seamless interface for generating and managing wallets for both **Solana** and **Ethereum** blockchains directly from your browser.

## Features

- **Multi-Chain Support**: Generate and manage wallets for both Solana and Ethereum.
- **Secure Key Generation**: Uses industry-standard BIP39 for mnemonic generation and ED25519/SECP256K1 for key derivation.
- **Local Security**: All keys and recovery phrases are stored locally in your browser's local storage. **Keys never leave your device.**
- **Wallet Management**:
  - Generate new wallets from a single seed phrase.
  - Add multiple accounts per chain.
  - View Public and Private keys (with visibility toggles).
  - Delete specific wallets or clear all data instantly.
- **Real-Time Balances**: View current balances for your wallets (requires RPC configuration).
- **Responsive Design**: Fully responsive UI built with Tailwind CSS, ensuring a great experience on desktop and mobile.
- **Dark/Light Mode**: Built-in theme support.

## Tech Stack

- **Framework**: [Next.js](https://nextjs.org/) (App Router)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) & [Shadcn/ui](https://ui.shadcn.com/)
- **Animations**: [Framer Motion](https://www.framer.com/motion/)
- **Crypto Libraries**:
  - `@solana/web3.js`
  - `ethers`
  - `bip39`
  - `tweetnacl`
  - `bs58`

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/zoro-00/Web-Wallet.git
    cd Web-Wallet
    ```

2.  **Install dependencies:**
    Navigate to the project directory (if it's in a subdirectory like `projekt-kosh`) and install:
    ```bash
    cd projekt-kosh
    npm install
    ```

### Configuration

Create a `.env.local` file in the root of the project to configure your RPC endpoints (optional but recommended for balance fetching):

```env
NEXT_PUBLIC_SOL_RPC_URL=https://api.mainnet-beta.solana.com
NEXT_PUBLIC_ETH_RPC_URL=https://cloudflare-eth.com
```

### Running the App

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## Security Note

This wallet is intended for educational and development purposes. While it uses standard cryptographic libraries, **always exercise caution** when handling real assets. For maximum security with large amounts of funds, consider using a hardware wallet.

## License

MIT