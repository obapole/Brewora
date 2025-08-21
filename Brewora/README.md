# Brewora 🧪✨

A magical decentralized brewing protocol built on the Stacks blockchain, where alchemists can stake ingredients to automatically brew valuable elixirs over time.

## Overview

Brewora is a yield farming smart contract that gamifies DeFi staking with magical brewing mechanics. Users (alchemists) deposit ingredient tokens into the brewing cauldron and earn elixir tokens as rewards based on time and brewing potency. The longer ingredients brew and the higher the potency, the more elixirs are produced.

## Key Features

- **Automated Brewing**: Elixirs are automatically generated over time based on staked ingredients
- **Adjustable Potency**: Master alchemist can modify brewing potency to control reward rates
- **Flexible Staking**: Add or remove ingredients at any time
- **SIP-010 Compatible**: Works with any SIP-010 compliant tokens
- **Precision Math**: Uses high-precision calculations to ensure accurate reward distribution

## How It Works

1. **Establishment**: A master alchemist establishes the brewery with two SIP-010 tokens (ingredient and elixir)
2. **Adding Ingredients**: Alchemists deposit ingredient tokens to start brewing
3. **Brewing Process**: Elixirs accumulate automatically based on time elapsed and brewing potency
4. **Collection**: Alchemists can collect their brewed elixirs at any time
5. **Ingredient Removal**: Alchemists can withdraw their ingredient tokens when needed

## Contract Architecture

### Core Variables
- `elixir-token-contract`: The token contract for elixir rewards
- `ingredient-token-contract`: The token contract for staking ingredients
- `brewing-potency`: Rate at which elixirs are produced (1-1000)
- `cumulative-elixir-per-ingredient`: Tracks total elixir generation per ingredient
- `brewing-ingredients`: Total ingredients currently brewing
- `master-alchemist`: Admin who can adjust brewing parameters

### Reward Calculation
```
Elixir Yield = (Time Elapsed × Brewing Potency) / Precision Factor
Elixir Per Ingredient = Total Yield / Total Brewing Ingredients
User Rewards = (User Ingredients × Cumulative Elixir Per Ingredient) - User Debt
```

## Public Functions

### `establish-brewery`
```clarity
(establish-brewery (elixir-token <potion-token>) (ingredient-token <potion-token>))
```
Initializes the brewery with elixir and ingredient token contracts. Can only be called once.

**Parameters:**
- `elixir-token`: SIP-010 token contract for rewards
- `ingredient-token`: SIP-010 token contract for staking

**Returns:** `(ok true)` on success

### `add-ingredients`
```clarity
(add-ingredients (amount uint) (ingredient-token <potion-token>))
```
Stakes ingredient tokens to start brewing elixirs.

**Parameters:**
- `amount`: Number of ingredient tokens to stake
- `ingredient-token`: The ingredient token contract

**Returns:** Token transfer result

### `remove-ingredients`
```clarity
(remove-ingredients (amount uint) (ingredient-token <potion-token>))
```
Unstakes ingredient tokens from the brewery.

**Parameters:**
- `amount`: Number of ingredient tokens to unstake
- `ingredient-token`: The ingredient token contract

**Returns:** Token transfer result

### `collect-elixirs`
```clarity
(collect-elixirs (elixir-token <potion-token>))
```
Claims accumulated elixir rewards.

**Parameters:**
- `elixir-token`: The elixir token contract

**Returns:** Token transfer result

### `adjust-brewing-potency`
```clarity
(adjust-brewing-potency (new-potency uint))
```
Adjusts the brewing potency rate (master alchemist only).

**Parameters:**
- `new-potency`: New potency value (1-1000)

**Returns:** `(ok true)` on success

## Read-Only Functions

### `get-brewing-potency`
Returns the current brewing potency rate.

### `get-total-ingredients`
Returns the total amount of ingredients currently brewing.

### `get-alchemist-info`
```clarity
(get-alchemist-info (alchemist principal))
```
Returns brewing information for a specific alchemist:
- `brewing-amount`: Amount of ingredients staking
- `elixir-debt`: Debt tracking for reward calculations
