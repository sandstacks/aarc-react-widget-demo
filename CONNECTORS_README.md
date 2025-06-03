# Aarc Wallet Connectors

This document explains how to integrate Aarc's Fund Kit Widget with different wallet providers. The Aarc widget is designed to be provider-agnostic, allowing you to use your preferred wallet connection method while maintaining a consistent user experience.

## Overview

Aarc's Fund Kit Widget can be integrated with any wallet provider that implements the `BlockchainSigner` interface. This includes popular providers like:
- Web3Modal (ethers.js)
- Wagmi
- Thirdweb
- Custom EIP-1193 providers

## Core Components

### 1. BlockchainSigner Interface

The `BlockchainSigner` interface is the key to making Aarc work with any wallet provider:

```typescript
interface BlockchainSigner {
  signer: any; // Your wallet provider's signer instance
  blockChainExplorerUrl?: string;
  
  sendTransaction(transaction: AarcTransaction): Promise<string>;
}
```

### 2. InitAarcWithEthWalletListener

This component handles all iframe communication and wallet integration:

```tsx
<InitAarcWithEthWalletListener
  client={aarcClient}
  chains={chains}
  chainId={currentChainId}
  address={walletAddress}
  disconnectAsync={handleDisconnect}
  onClickConnect={handleConnect}
  walletClient={walletAdapter}
  switchChain={handleSwitchChain}
/>
```

## Integration Examples

### 1. Web3Modal (ethers.js v5)

```typescript
import { BlockchainSigner, AarcTransaction } from '@aarc-xyz/eth-connector';
import { ethers } from 'ethers';

export class EthersWalletAdapter implements BlockchainSigner {
  public signer: ethers.Signer;
  public blockChainExplorerUrl?: string;

  constructor(signer: ethers.Signer) {
    this.signer = signer;
  }

  async sendTransaction(transaction: AarcTransaction): Promise<string> {
    try {
      // Handle chain switching if needed
      if (transaction.chainId) {
        const currentChainId = await this.signer.getChainId();
        if (currentChainId !== Number(transaction.chainId)) {
          await this.signer.provider?.send('wallet_switchEthereumChain', [
            { chainId: `0x${Number(transaction.chainId).toString(16)}` }
          ]);
        }
      }

      // Send the transaction
      const tx = await this.signer.sendTransaction({
        to: transaction.to,
        data: transaction.data,
        value: transaction.value ? ethers.BigNumber.from(transaction.value) : undefined,
        gasLimit: transaction.gasLimit ? ethers.BigNumber.from(transaction.gasLimit) : undefined,
      });

      const receipt = await tx.wait();
      return receipt.transactionHash;
    } catch (error) {
      // Handle chain mismatch errors
      if (error instanceof Error && error.message.includes('chain')) {
        // Attempt to switch chain and retry
        // Implementation details...
      }
      throw error;
    }
  }
}
```

Usage with Web3Modal:
```tsx
function YourApp() {
  const { provider } = useWeb3Modal();
  const [signer, setSigner] = useState<ethers.Signer | null>(null);
  const [address, setAddress] = useState<string | undefined>();

  useEffect(() => {
    if (provider) {
      const ethersProvider = new ethers.providers.Web3Provider(provider);
      const newSigner = ethersProvider.getSigner();
      setSigner(newSigner);
      newSigner.getAddress().then(setAddress);
    }
  }, [provider]);

  const aarcWalletClient = useMemo(() => {
    if (!signer) return undefined;
    return new EthersWalletAdapter(signer);
  }, [signer]);

  return (
    <InitAarcWithEthWalletListener
      client={yourAarcClient}
      chains={yourChains}
      chainId={signer ? await signer.getChainId() : undefined}
      address={address}
      disconnectAsync={async () => {
        // Your disconnect logic
      }}
      onClickConnect={async () => {
        // Your connect logic
      }}
      walletClient={aarcWalletClient}
      switchChain={async ({ chainId }) => {
        if (signer?.provider) {
          await signer.provider.send('wallet_switchEthereumChain', [
            { chainId: `0x${chainId.toString(16)}` }
          ]);
        }
      }}
    />
  );
}
```

### 2. Wagmi

See the implementation in `src/Wagmi/adapters/WagmiWalletAdapter.ts` for a complete example of integrating with Wagmi.

### 3. Thirdweb

See the implementation in `src/ThirdWeb/ThirdwebEthereumSigner.ts` for a complete example of integrating with Thirdweb.

## Best Practices

1. **Single Source of Truth**: Use your existing wallet connection as the single source of truth for wallet state.

2. **Error Handling**: Implement robust error handling, especially for:
   - Chain switching
   - Transaction failures
   - Network errors

3. **Chain Management**: Ensure your adapter properly handles:
   - Chain switching
   - Chain addition (if needed)
   - Chain ID validation

4. **Transaction Handling**: Your adapter should:
   - Handle gas estimation
   - Support transaction customization
   - Provide proper error messages

## Common Issues and Solutions

1. **Chain Mismatch Errors**
   - Implement automatic chain switching
   - Add proper error recovery
   - Handle chain addition requests

2. **Transaction Failures**
   - Implement proper error handling
   - Add retry logic where appropriate
   - Provide clear error messages

3. **Provider Compatibility**
   - Ensure your provider implements all required EIP-1193 methods
   - Handle provider-specific quirks
   - Test with multiple wallet types

## Contributing

We welcome contributions! If you've implemented a new wallet adapter or improved an existing one, please:

1. Fork the repository
2. Create a new branch
3. Add your implementation
4. Include tests
5. Submit a pull request

## Support

For additional help:
- Join our [Discord community](https://discord.com/invite/XubvAjtpM7)
- Check our [documentation](https://docs.aarc.xyz)
- Open an issue on GitHub
