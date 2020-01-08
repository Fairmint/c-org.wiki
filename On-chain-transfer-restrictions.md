# Whitelist contract specifications
v0.9

As the c-org contract issues securities, it is important that transfer restrictions can be enforced on-chain. To do so, we're using a `whitelist` contract following (but not fully implementing) the [ERC 1404](https://github.com/ethereum/EIPs/issues/1404) that defines the `detectTransferRestriction()` method.

As a first implementation, we apply the US securities laws to all investors worldwide as a simplification. Dealing with the different laws from different jurisdictions will be done at a later date. 

## General Approach

We care about:
1. preventing non KYCed addresses from buying FAIRs
2. preventing KYCed addresses to be able to buy before a certain date.
3. preventing KYCed addresses from selling or transferring more FAIRs than what they have currently under locked-up
and we should have a different rule for a buy/sell from the c-org vs a buy/sell from uniswap:
1. buying and selling from the c-org is where those above restrictions apply
2. buying from uniswap is not attached to any restriction other than being KYCed
3. selling to uniswap is not attached to any restriction other than being KYCed

## Data structures

### KYC: `authorized` map

Only KYCed investors can interact with the c-org contract. An `authorized` map of KYCed ethereum addresses is being maintained. Everytime a new investor successfully passes KYC, he/she is added to the `authorized` map with the following informations: `[accreditation_status,lockup_length,total_tokens_locked,pointer]`
1. `accreditation_status` is the accreditation status of the investor: `0` for unknown, `1` for non-accredited and `2` for accredited
2. `lockup_length` is the lockup time (in months) he needs to comply to in his jurisdiction
3. `total_tokens_locked` is the total number of tokens locked at the time of last token purchase
4. `pointer` is a sequence of integers starting from `0` that defines the pointer to the last lockup entry in the `lockup` map. `0` means that there is not entry in the `lockup` table.

Example:
```
authorized: {
    `0x873dfbf899d6f74f6d9d21a05b7d80da792f7692`: [2,12,0,0],
    `0x923dfbf899d6f74f6d9d21a05b7d80da792a5230`: [2,6,12234,3],
    `0x112lopf899d6f74f6d9d21a05b7d80da792x7651`: [1,0,0,0]
}
```
In the above example:
* the first account belongs to an accredited investor who must observe a `12` months lockup period but has not yet bought any tokens.
* the second account belongs to an accredited investor who must observe a `6` months lockup period and had `12234` tokens locked at the time of his last token purchase and his last lockup entry in the `lockup` map was `3`.
* the third account belongs to a non-accredited investor

### Transfer restrictions: `lockup` map

The `lockup` map registers the actual purchases of FAIRs and their associated lockup expiration date in the form `[lockup_expiration_date,nb_tokens_locked]`. Example:
```
lockup: {
    `0x923dfbf899d6f74f6d9d21a05b7d80da792a5230`: {
        1: [1578460947,234],
        2: [1579461955,2000],
        3: [1580462066,10000]
    },
    `0x098s8wf899d6f74f6d9d21a05b7d80da792z7120`: {
        1: [1566460033,100],
    }
}
```

## Business logic

### Approve(accreditation_status,lockup_length)

Calling `approve()` registers an ethereum address in the whitelist contract. It does so by adding an entry in the `authorized` map with the `accreditation_status` and the `lockup_length` to be used for this account.

### buy()

Every `buy()` increases the `total_tokens_locked` in the `authorized` map accordingly and adds an entry in the `lockup` map using `lockup_length` as a base to calculate the `lockup_expiration_date`.

### sell() or transfer()

And then when there is a sell or transfer:
1. the number of tokens who have their lockup date expired (`tokens_expired`) is calculated by walking the map sequentially from the `pointer` in the `authorized` map until it finds a `lockup_expiration_date` in the future and then `pointer` in the `authorized` map is updated. While walking the map, if the entry is expired it is deleted.
2. `total_tokens_locked` is updated by substracting `tokens_expired` from it.
3. if the number of tokens of the account minus the number of tokens sold (or transferred) is inferior to `total_tokens_locked` then the operation is aborted else, it can move forward.

## pay()

If a customer is KYCed and decides to pay on-chain using the `pay()` method of the c-org contract, he/she can decide to receive the FAIRs minted by his/her transaction. These FAIRs are also subject to the same transfer restrictions as `buy()`. So what as been described for `buy()` applies for `pay()` as well.

If the customer pays from a non-KYCed address, he cannot receive the FAIRs minted by his/her transaction.