# Reward calls

### Claim rewards

Claim earned rewards. The rewards will be transferred to the account.

```js
// check you have rewards to claim:
sfcc.pendingRewards("0xAddress", validatorID) // returns: rewards amount
// claim rewards:
sfcc.claimRewards(validatorID, {from: "0xAddress"})
```

#### Checks
- Delegation `pendingRewards` is greater than zero

### Claim rewards

Restake earned rewards. Rewards will be added to the stake amount.

If a part of the reward received for locked up stake, then this reward will be added to the `locked stake`.

```js
// check you have rewards to claim:
sfcc.pendingRewards("0xAddress", validatorID) // returns: rewards amount
// restaje rewards:
sfcc.restakeRewards(validatorID, {from: "0xAddress"})
```

#### Checks
- Delegation `pendingRewards` is greater than zero
- `Validator's stake` is less or equal to `16.0` * `validator's self-stake`
