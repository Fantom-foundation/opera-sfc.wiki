# Validator calls

### Create validator

Create a new validator

Current minimum stake is `sfcc.minSelfStake()`

`pubkey` is a public key used to authenticate future validator's consensus messages. `pubkey` cannot be changed after the call

The call creates a self-delegation with the specified amount. Validator uses the same calls as other delegators. Visit [delegation calls](Delegation-calls-reference), [reward calls](Reward-calls-reference), [lockup calls](Lockup-calls-reference) for additional details

```js
sfcc.createValidator("0xPubkey", {from:"0xAddress", value: web3.toWei("amount", "ftm")})
```

#### Checks
- Self-stake amount is greater or equal to `sfcc.minSelfStake()`
- This address wasn't used for other validator
- `pubkey` is not empty
