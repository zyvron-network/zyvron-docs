ZYVRON Smart Contracts
Deployed Contracts (Testnet Alpha)
Contract
Address
Description
ZVRToken
0xcf7ed3acca5a467e9e704c703e8d87f634fb0fc9
Native token 10B supply
ZyvronResourceRegistry
0xcf7ed3acca5a467e9e704c703e8d87f634fb0fc9
Native asset management
ZyvronBlueprintEngine
0xdc64a140aa3e981100a9beca4e685f962f0cf6c9
Reusable contract system
ZyvronBadgeControl
0x5fc8d32690cc91d4c39d9d3abcbd16989f875707
NFT/SBT access control
ZyvronStaking
0x0165878a594ca255338adfa4d48449f69242eb8f
Validator staking
ZyvronGovernance
0xa513e6e4b8f2a923d98304ec87f64353c4d5c853
On-chain voting
ZyvronFaucet
0x2279b7a0a67db372996a5fab50d91eaa73d2ebe6
Testnet faucet
ZyvronDEX
0x8a791620dd6260079bf849dc5567adc3f2fdc318
AMM DEX
ZyvronLending
0x610178da211fef7d417bc0e6fed39f05609ad788
Collateral lending
ZyvronNFT
0xb7f8bc63bbcad18155201308c8f3540b07f84f5e
NFT collections
ZyvronMultisig
0xa51c1fc2f0d1a1b8494ed1fe312d7c3a78ed91c0
Treasury multisig
Core Innovation
Resource Registry (NRS-1)
Assets are native to the platform — not siloed contracts.
// Create a token in ONE call — no contract deployment needed!
registry.createResource(
    "MyToken", "MTK", "ipfs://...",
    ResourceType.FUNGIBLE,
    1_000_000 * 1e18,
    true,  // transferable
    true,  // burnable
    100    // 1% royalty
);
Blueprint Engine
Deploy once, instantiate forever, earn royalties automatically.
// Register your DEX as a Blueprint
uint256 bpId = engine.registerBlueprint{value: 0.05 ether}(
    "My DEX", "AMM exchange", "DEX",
    dexImplementation, 200, "1.0.0"
);

// Anyone deploys their own DEX from your blueprint
address myDEX = engine.deployComponent(bpId, "My DEX", "");
Badge Access Control
Replace fragile address checks with badge permissions.
// Instead of: require(msg.sender == owner)
// Use this:
require(badgeControl.hasBadge(msg.sender, ADMIN_BADGE_ID), "No badge");
