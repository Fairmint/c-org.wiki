# Whitelist contract specifications
*Status: DRAFT*

As the c-org contract issues securities, it is important that transfer restrictions can be enforced on-chain. To do so, we're using a `whitelist` contract following (but not fully implementing) the [ERC 1404](https://github.com/ethereum/EIPs/issues/1404) that defines the `detectTransferRestriction()` method.

As a first implementation, we apply the US securities laws to all investors worldwide as a simplification. Dealing with the different laws from different jurisdictions will be done at a later date. The business logic behind `detectTransferRestriction()` is the following:

## KYC

Only KYCed investors can interact with the c-org contract. An `authorized` map of KYCed ethereum addresses is being maintained. Everytime a new investor successfully passes KYC, he/she is added to the `authorized` map with the lockup time (in months) he needs to comply with in this jurisdiction. Example: `0x873dfbf899d6f74f6d9d21a05b7d80da792f7692 => 12`.

## Buy()

Once the investor is KYCed he can `buy()` FAIRs from the c-org contract but he cannot sell to a c-org or transfer its FAIRs. Indeed, a 1 year lockup is being applied to every new purchase of FAIRs. So every time, an investor buys FAIRs, a new entry is added in the `lockup` map associated with the ETH address:
```
[
  [<end_of_lockup1>,<nb_FAIRs_locked>],
  [<end_of_lockup2>,<nb_FAIRs_locked>]
]
```

## Pay()

If a customer is KYCed and decides to pay on-chain using the `pay()` method of the c-org contract, he/she can decide to receive the FAIRs minted by his/her transaction. These FAIRs are also subject to the same transfer restrictions as `buy()`. So what as been described for `buy()` applies for `pay()` as well.

## Sell() and Transfer()

When an investor tries to `sell()` FAIRs, the number of FAIRs he/she has locked (`locked_FAIRs`) is being computed by iterating over the `lockup` map. If `balanceOf(<seller>)-locked_FAIRs <= amount_sold` then the sell / transfer is aborted.


