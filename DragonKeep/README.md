# DragonKeep 🐉⚡

**A Mystical Treasury and Enchantment Protocol on Stacks Blockchain**

DragonKeep is a decentralized magical treasury smart contract that allows users to enchant artifacts through mystical vaults. Users can stake STX tokens (called "essence") in various vaults to earn magical rewards over time through an enchantment ritual system.

## 🔮 Core Concepts

### The Dragon Keeper
- **Admin Role**: The Dragon Keeper is the contract administrator who manages vaults and system operations
- **Powers**: Create vaults, manage mana pool, emergency functions, transfer keepership
- **Default**: Set to the contract deployer

### Mystical Vaults
- **Purpose**: Different types of enchantment chambers for various artifacts
- **Properties**: Each vault has artifact type, enchantment power, minimum essence cost, and ritual duration
- **Rewards**: Generate magical rewards based on enchantment power and time

### Enchantment Rituals
- **Staking Mechanism**: Users commit STX essence to begin enchantment rituals
- **Time-Based**: Rewards accumulate over time based on blocks (referred to as "moons")
- **Flexible Duration**: Each vault has a minimum ritual duration requirement

## 📋 Contract Features

### For Users (Enchanters)
- **Begin Ritual**: Stake STX in a vault to start earning magical rewards
- **Claim Magic**: Harvest accumulated magical rewards from active rituals
- **End Ritual**: Complete ritual and withdraw original essence after minimum duration
- **View Progress**: Check ritual status and accumulated magic

### For Dragon Keeper (Admin)
- **Create Vaults**: Set up new enchantment vaults with custom parameters
- **Manage Vaults**: Update vault settings and activate/deactivate vaults
- **Replenish Mana**: Add STX to the mana pool for user rewards
- **Emergency Controls**: Seal/unseal the keep, emergency withdrawals
- **Transfer Keepership**: Pass admin rights to another address

## 🏗️ Technical Architecture

### Data Structures

#### Mystical Vaults
```clarity
{
  artifact-type: string-ascii 32,    // Type of artifact (e.g., "Sacred Sword")
  enchantment-power: uint,           // Base reward rate multiplier
  min-essence-cost: uint,            // Minimum STX required to enter
  ritual-duration: uint,             // Minimum blocks before withdrawal
  total-enchanted: uint,             // Total STX currently staked
  active: bool                       // Whether vault accepts new rituals
}
```

#### Enchanter Chambers
```clarity
{
  essence-committed: uint,           // STX amount staked
  ritual-start: uint,                // Block height when ritual began
  last-channeling: uint,             // Last block when magic was calculated
  magic-accumulated: uint            // Unclaimed magic rewards
}
```

### Reward Calculation
The magic reward formula uses an annual rate calculation:
```
magic = (essence × enchantment-power × blocks-elapsed) / 52560
```
Where 52560 represents approximate blocks per year on Stacks.

## 🚀 Getting Started

### For Enchanters

1. **Choose a Vault**: Check available vaults and their requirements
   ```clarity
   (contract-call? .dragonkeep get-vault-info u1)
   ```

2. **Begin Ritual**: Stake STX essence in your chosen vault
   ```clarity
   (contract-call? .dragonkeep begin-ritual u1 u1000000) ;; 1 STX
   ```

3. **Monitor Progress**: Check your accumulated magic
   ```clarity
   (contract-call? .dragonkeep calculate-channeled-magic tx-sender u1)
   ```

4. **Claim Rewards**: Harvest your magical rewards
   ```clarity
   (contract-call? .dragonkeep claim-magic u1)
   ```

5. **End Ritual**: Withdraw your essence after minimum duration
   ```clarity
   (contract-call? .dragonkeep end-ritual u1)
   ```

### For Dragon Keeper

1. **Create Vault**: Set up a new enchantment vault
   ```clarity
   (contract-call? .dragonkeep create-vault "Sacred Sword" u100 u1000000 u144) ;; ~1 day duration
   ```

2. **Replenish Mana**: Add STX to reward pool
   ```clarity
   (contract-call? .dragonkeep replenish-mana u10000000) ;; 10 STX
   ```

3. **Update Vault**: Modify vault parameters
   ```clarity
   (contract-call? .dragonkeep update-vault u1 u150 true)
   ```

## 📖 Function Reference

### Read-Only Functions

| Function | Description | Returns |
|----------|-------------|---------|
| `get-dragon-keeper` | Get current dragon keeper address | `principal` |
| `is-keep-sealed` | Check if keep is sealed | `bool` |
| `get-vault-info` | Get vault configuration | `vault-info` or `none` |
| `get-enchanter-chamber` | Get user's ritual info | `chamber-info` or `none` |
| `calculate-channeled-magic` | Calculate pending magic rewards | `uint` |
| `get-total-vaults` | Get number of vaults created | `uint` |
| `get-keep-treasury` | Get total STX in treasury | `uint` |
| `get-mana-pool` | Get available reward pool | `uint` |

### Public Functions

#### User Functions
| Function | Description | Parameters |
|----------|-------------|------------|
| `begin-ritual` | Start enchantment ritual | `vault-id`, `essence` |
| `end-ritual` | Complete ritual and withdraw | `vault-id` |
| `claim-magic` | Claim accumulated rewards | `vault-id` |

#### Admin Functions (Keeper Only)
| Function | Description | Parameters |
|----------|-------------|------------|
| `create-vault` | Create new vault | `artifact-type`, `enchantment-power`, `min-essence-cost`, `ritual-duration` |
| `update-vault` | Modify vault settings | `vault-id`, `enchantment-power`, `active` |
| `replenish-mana` | Add STX to reward pool | `amount` |
| `toggle-keep-seal` | Seal/unseal the keep | None |
| `transfer-keepership` | Transfer admin rights | `new-keeper` |
| `emergency-hoard` | Emergency STX withdrawal | `amount` |

## ⚠️ Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 400 | `err-keeper-only` | Function requires dragon keeper privileges |
| 401 | `err-not-authorized` | Caller not authorized for this action |
| 402 | `err-insufficient-essence` | Not enough STX balance |
| 403 | `err-invalid-essence` | Invalid essence amount (must be > 0) |
| 404 | `err-vault-not-found` | Specified vault doesn't exist |
| 405 | `err-already-enchanting` | User already has active ritual in vault |
| 406 | `err-not-enchanting` | User has no active ritual in vault |
| 407 | `err-invalid-vault` | Vault is inactive or invalid |
| 408 | `err-keep-sealed` | Keep is sealed, operations suspended |
| 409 | `err-invalid-ritual` | Invalid ritual parameters |
| 410 | `err-enchantment-incomplete` | Ritual duration not yet complete |

## 🛡️ Security Features

- **Access Control**: Dragon Keeper role with specific privileges
- **Emergency Stop**: Keep sealing mechanism to halt operations
- **Time Locks**: Minimum ritual durations prevent instant withdrawals
- **Balance Checks**: Validates sufficient funds before operations
- **State Validation**: Prevents double-spending and invalid states

## 💡 Use Cases

1. **Yield Farming**: Stake STX to earn rewards over time
2. **Gaming Integration**: Use as backbone for RPG-style staking mechanics
3. **DeFi Protocols**: Building block for more complex financial products
4. **Community Rewards**: Incentivize long-term participation

## 🚧 Important Notes

- **Block Time**: Calculations assume Stacks block time for annual rates
- **Mana Pool**: Rewards depend on Dragon Keeper replenishing the mana pool
- **Emergency Functions**: Dragon Keeper has emergency withdrawal capabilities
- **No Automatic Compounding**: Users must manually claim and re-stake rewards