# Whitelist contract specifications
v0.9

As the c-org contract issues securities, it is important that transfer restrictions can be enforced on-chain. To do so, we're using a `whitelist` contract that implements the [ERC 1404](https://github.com/ethereum/EIPs/issues/1404) and its `detectTransferRestriction()` method to which we're adding some methods necessary to meet Fairmint's needs.

## General overview

We care about:
1. preventing non KYCed addresses from buying FAIRs
2. preventing KYCed addresses to be able to buy before a certain date.
3. preventing KYCed addresses from selling or transferring more FAIRs than what they have currently under locked-up

We should have a different rule for a buy/sell from the c-org vs a buy/sell from a DAMM (a Decentralized Automated Market Maker like uniswap):
1. buying and selling from the c-org is where those above restrictions apply
2. buying from the DAMM is not attached to any restriction other than being KYCed
3. selling to the DAMM is not attached to any restriction other than being KYCed

## Operators

The whitelist contract features an operator role. The contract owner can add or remove operators. Any operator can update kyc entries.
This features is particularly useful to let trusted third party (like trusted exchanges), register their KYCed users.

## Data structures

### Cross-jurisdictions transfers: `jurisdictions` table

A jurisdiction is defined as a category with specific legal rules to which an investor belongs. An investor can only belong to one and only one jurisdiction. Each jurisdiction has its own unique `jurisdiction_id`. The list of jurisdictions and their associated `jurisdiction_id` is a convention defined off-chain. The convention can be updated or modified at any time, in which case the data structures discussed below should be updated accordingly.

For this smart-contract, we'll follow the following convention for our list of jurisdictions:
```
{
    0 => "Not KYCed",
    1 => "Rest Of the World (ROW)",
    2 => "US non-accredited",
    3 => "US accredited",
    4 => "France"
}
```
To each jurisdiction, corresponds a `lockup_length` which is the lock-up time imposed by the jurisdiction after purchasing a FAIR token. In our case, to start, we'll impose the US securities law rules to every investor, so we have the following `lockup_length` table:
```
lockup_length = {
    0 => 0,
    1 => 12,
    2 => 12,
    3 => 12,
    4 => 12
}
```
Likewise, each jurisdiction has tranfer rules against every other jurisdiction. So we define `jurisdiction_flows`, a matrix of bits that explicitely tells which transfers are allowed and which transfers are prohibited for each jurisdiction.
```
jurisdictions_flows = [
    0 0 0 0 0 # not-kyced / default value
    0 1 1 1 1 # ROW
    0 1 1 1 1 # US non-accredited
    0 1 1 1 1 # US accredited
    0 1 1 1 1 # France
]
```
Technically, this structure will be stored as an array of integers:
```
jurisdictions_flows = [0,14,14,14]
```
So, concretely, when the contract needs to verify if a US non-accredited investor can sell its tokens to a US accredited investor, it can test it using a bitmask:
```
can_transfer=((jurisdictions_flows[from_jurisdiction_id] & (1 << to_jurisdiction_id)) > 0)
```
which, with the present example, would give:
```
can_transfer=((jurisdictions_flows[2] & (1 << 3)) > 0)
can_transfer=((14 & 8) > 0)
can_transfer=(8 > 0)
can_transfer=true
```

It's important to note that an allowed transfer from jurisdiction A to jurisdiction B can only be performed if the lock-up period for the tokens being sent has expired.

#### Associated methods

* `updateLockupLength(jurisdiction_id,lockup_length)` to update a the lockup length of a given jurisdiction or to register the lockup length of a new jurisdiction
* `updateJurisdictionsFlows(jurisdictionsFlows)` to update the current `jurisdictions_flows` matrix.

### KYC: `authorized` map

Only KYCed investors can interact with the c-org contract. An `authorized` map of KYCed ethereum addresses is being maintained. Everytime a new investor successfully passes KYC, he/she is added to the `authorized` map with the following informations: `[jurisdiction_id,lockup_length,total_tokens_locked,start_pointer,end_pointer]`
1. `jurisdiction_id` is the jurisdiction of the investor (cf jurisdictions above)
2. `lockup_length` is the lockup time (in months) he needs to comply to in his jurisdiction
3. `total_tokens_locked` is the total number of tokens locked at the time of last token purchase
4. `start_pointer` is a pointer to the first entry in the `lockup` map to lookup.
5. `end_pointer` is a pointer to the last entry in the `lockup` map to lookup. `end_pointer=0` means that there is not entry in the `lockup` table.

Example:
```
authorized: {
    `0x873dfbf899d6f74f6d9d21a05b7d80da792f7692`: [3,12,0,0,0],
    `0x923dfbf899d6f74f6d9d21a05b7d80da792a5230`: [3,6,12234,0,5],
    `0x112lopf899d6f74f6d9d21a05b7d80da792x7651`: [2,0,0,0,0]
}
```
In the above example:
* the first account belongs to an accredited investor who must observe a `12` months lockup period but has not yet bought any tokens.
* the second account belongs to an accredited investor who must observe a `6` months lockup period and had `12234` tokens locked at the time of his last token purchase. Start entry in this investor's `lockup` map is `0` and last entry in the `lockup` map is `5`.
* the third account belongs to a non-accredited investor

#### Associated methods

* `approve(address, jurisdiction_id, lockup_length)`. Calling `approve()` registers an ethereum address in the whitelist contract. It does so by adding an entry in the `authorized` map with the `jurisdiction_id` and the `lockup_length` to be used for this address.
* `updateAddress(address, jurisdiction_id, lockup_length)`. Updates the address `jurisdiction_id` and/or `lockup_length`.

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

#### Associated methods

* `addLockup(address,lockup_expiration_date,nb_tokens_locked)`. Allows whitelist operators to add token lockups manually. Note that: this method should also take care of updating the `start_pointer` and `end_pointer` if necessary.

## Business logic

### buy()

Every `buy()`:
1. increases the `total_tokens_locked` in the `authorized` map accordingly
2. adds an entry in the `lockup` map using `lockup_length` as a base to calculate the `lockup_expiration_date`
3. updates the `end_pointer` of the address entry in the `authorized` map.

Important to note that a new entry is only added if the new `lockup_expiration_date` is separated by more than `lockup_granularity` from the previous `lockup_expiration_date`. `lockup_granularity` prevents to many entries to be added in the `lockup` map, which is especially useful in scenrios where many automated buys occur.

### sell() or transfer()

When there is a sell or transfer:
1. the number of tokens who have their lockup date expired (`tokens_expired`) is calculated by walking the map sequentially from the `start_pointer` in the `authorized` map until it finds `end_pointer` or a `lockup_expiration_date` in the future. Then `start_pointer` in the `authorized` map is updated. While walking the map, if the entry is expired it is deleted.
2. `total_tokens_locked` is updated by substracting `tokens_expired` from it.
3. if the number of tokens of the account minus the number of tokens sold (or transferred) is inferior to `total_tokens_locked` then the operation is aborted else, it can move forward.

### pay()

If a customer is KYCed and decides to pay on-chain using the `pay()` method of the c-org contract, he/she can decide to receive the FAIRs minted by his/her transaction. These FAIRs are also subject to the same transfer restrictions as `buy()`. So what as been described for `buy()` applies for `pay()` as well.

If the customer pays from a non-KYCed address, he cannot receive the FAIRs minted by his/her transaction.