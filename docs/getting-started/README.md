# Getting Started with ZYVRON

## Add to MetaMask

1. Open MetaMask
2. Tap network selector → "Add Network" → "Add manually"
3. Enter:
   - Network Name: `ZYVRON Network`
   - Chain ID: `7717`
   - Symbol: `ZVR`
   - RPC URL: Coming soon (Testnet Beta)

## Claim Testnet ZVR

Use ZyvronFaucet contract to claim 100 ZVR every 24 hours:
- Contract: `0x2279b7a0a67db372996a5fab50d91eaa73d2ebe6`
- Call: `claim()`
- Amount: 100 ZVR per claim
- Cooldown: 24 hours
- Max claims: 10 per address

## Deploy Your First Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

// Simple contract on ZYVRON Network
contract MyFirstZyvronContract {
    string public message = "Hello ZYVRON!";
    address public owner;

    constructor() {
        owner = msg.sender;
    }

    function setMessage(string memory _msg) external {
        require(msg.sender == owner, "Not owner");
        message = _msg;
    }
}
Deploy to ZYVRON testnet (Chain ID: 7717) using any EVM tool:
Remix IDE
Hardhat
Foundry
