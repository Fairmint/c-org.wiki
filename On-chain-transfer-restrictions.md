# Whitelist contract specifications
v0.9

As the c-org contract issues securities, it is important that transfer restrictions can be enforced on-chain. To do so, we're using a `whitelist` contract that implements the [ERC 1404](https://github.com/ethereum/EIPs/issues/1404) and its `detectTransferRestriction()` method to which we're adding some methods necessary to meet Fairmint's needs.

## Operators

The whitelist contract features an operator role. The contract owner can add or remove operators. Any operator can update kyc entries.
This features is particularly useful to let trusted third party (like trusted exchanges), register their KYCed users.

## Data structures

### Cross-jurisdictions transfers: `jurisdictions` table

A jurisdiction is defined as a category with specific legal rules to which an investor belongs. An investor can only belong to one and only one jurisdiction. Each jurisdiction has its own unique `jurisdiction_id`. The list of jurisdictions and their associated `jurisdiction_id` is a convention defined off-chain. The convention can be updated or modified at any time, in which case the data structures discussed below should be updated accordingly.

For this smart-contract, we'll follow the following convention for our list of jurisdictions:
```
jurisdictions = {
    0 => "Not KYCed",
    1 => "DAT",
    2 => "Rest Of the World (ROW)",
    3 => "US non-accredited",
    4 => "US accredited",
    5 => "France",
    6 => "Uniswap"
}
```
To each jurisdiction, corresponds a `lockup_length` which is the lock-up time imposed by the jurisdiction after purchasing a FAIR token. In our case, to start, we'll impose the US securities law rules to every investor, so we have the following `lockup_length` table:
```
lockup_length = {
    0 => 0,
    1 => 0,
    2 => 365*24*3600, // 1y expressed in seconds
    3 => 365*24*3600, // 1y expressed in seconds
    4 => 365*24*3600, // 1y expressed in seconds
    5 => 365*24*3600 // 1y expressed in seconds
    6 => 0
}
```
Likewise, each jurisdiction has tranfer rules against every other jurisdiction. So we define `jurisdiction_flows`, a map of map that explicitely tells which transfers are allowed and which transfers are prohibited for each jurisdiction.
```
jurisdictions_flows = {
    0: { // DAT
        1: false, // DAT cannot send tokens to non-KYCed users
        2: true, // DAT can send tokens to ROW users
        3: false, // DAT cannot send tokens to non-accredited US users (they can't buy)
        4: true, // DAT can send tokens to accredited US users
        5: true, // DAT can send tokens to french users
        6: true // DAT can send tokens to Uniswap
    },
    1: { // non-KYC-ed
        0: false, // A non-KYCed users cannot send tokens to the DAT
        2: false, // A non-KYCed users cannot send tokens to ROW users
        3: false, // A non-KYCed users cannot send tokens to US non-accredited users
        4: false, // A non-KYCed users cannot send tokens to US accredited users
        5: false, // A non-KYCed users cannot send tokens to french users
        6: false // A non-KYCed users cannot send tokens to Uniswap
    },
    2: { // ROW
        0: true, // ROW can send tokens to the DAT
        1: false, // ROW cannot send tokens to not KYC-ed users
        3: false, // ROW cannot send tokens to non-accredited US users
        4: true, // ROW can send tokens to accredited US users
        5: true, // ROW can send tokens to french users
        6: true // ROW can send tokens to Uniswap
    },
    3: { // US non-accredited
        0: true, // US non-accredited can send tokens to the DAT (they can sell)
        1: false, // US non-accredited cannot send tokens to non-KYCed users
        2: true, // US non-accredited can send tokens to ROW users
        4: true, // US non-accredited can send tokens to accredited US users
        5: true, // US non-accredited can send tokens to french users
        6: true // US non-accredited can send tokens to Uniswap
    },
    4: { // accredited US users
        0: true, // US accredited users can send tokens to the DAT
        1: false, // US accredited users cannot send tokens to non-KYCed users
        2: true, // US accredited users can send tokens to ROW users
        3: true, // US accredited users can send tokens to US non-accredited users (after lockup period is expired)
        5: true, // US accredited users can send tokens to french users
        6: true // US accredited users can send tokens to Uniswap
    },
    5: { // French users
        0: true, // French users can send tokens to the DAT
        1: false, // French users cannot send tokens to non-KYCed users
        2: true, // French users can send tokens to ROW users
        3: false, // French users cannot send tokens to non-accredited US users
        4: true, // French users can send tokens to accredited US users
        6: true, // French users can send tokens to Uniswap
    },
    6: { // Uniswap
        0: true, // Uniswap can send tokens to the DAT
        1: false, // Uniswap cannot send tokens to non-KYCed users
        2: true, // Uniswap can send tokens to ROW users
        3: true, // Uniswap can send tokens to non-accredited US users
        4: true, // Uniswap can send tokens to accredited US users
        5: true, // Uniswap can send tokens to french users
    }
}
```

It's important to note that an allowed transfer from jurisdiction A to jurisdiction B can only be performed if the lock-up period for the tokens being sent has expired.

#### Associated methods

* `updateLockupLength(jurisdiction_id,lockup_length)` to update a the lockup length of a given jurisdiction or to register the lockup length of a new jurisdiction
* `updateJurisdictionsFlows(jurisdinction_from,jurisdiction_to,accepted)` to update the current `jurisdictions_flows` matrix.

### KYC: `authorized` map

Only KYCed investors can interact with the c-org contract. An `authorized` map of KYCed ethereum addresses is being maintained. Everytime a new investor successfully passes KYC, he/she is added to the `authorized` map with the following informations: `[jurisdiction_id,total_tokens_locked,start_pointer,end_pointer]`
1. `jurisdiction_id` is the jurisdiction of the investor (cf jurisdictions above)
2. `user_id` is the user id of the investor, which defaults as the first ethereum address he approves
2. `total_tokens_locked` is the total number of tokens locked at the time of last token purchase
3. `start_pointer` is a pointer to the first entry in the `lockup` map to lookup.
4. `end_pointer` is a pointer to the last entry in the `lockup` map to lookup. `end_pointer=0` means that there is not entry in the `lockup` table.

Example:
```
authorized: {
    `0x873dfbf899d6f74f6d9d21a05b7d80da792f7692`: [3,`0x873dfbf899d6f74f6d9d21a05b7d80da792f7692`,0,0,0],
    `0x923dfbf899d6f74f6d9d21a05b7d80da792a5230`: [3,`0x923dfbf899d6f74f6d9d21a05b7d80da792a5230`,12234,0,5],
    `0x112lopf899d6f74f6d9d21a05b7d80da792x7651`: [2,`0x112lopf899d6f74f6d9d21a05b7d80da792x7651`,0,0,0]
}
```
In the above example:
* the first account belongs to an accredited investor who must observe a `12` months lockup period (as can be seen in the `lockup_length` table) but has not yet bought any tokens.
* the second account belongs to an accredited investor who must observe a `6` months lockup period and had `12234` tokens locked at the time of his last token purchase. Start entry in this investor's `lockup` map is `0` and last entry in the `lockup` map is `5`.
* the third account belongs to a non-accredited investor

#### Associated methods

* `approve(address, jurisdiction_id,user_id)`. Calling `approve()` registers or updates an ethereum address in the whitelist contract. It does so by adding or updating an entry in the `authorized` map with the `jurisdiction_id` and the `user_id` specified in parameters.

### Transfer restrictions: `lockup` map

The `lockup` map registers the actual purchases of tokens and their associated lockup expiration date in the form `[lockup_expiration_date,nb_tokens_locked]`:
```
user_id: {
    1: [lockup_expiration_date,nb_tokens_locked],
    2: [lockup_expiration_date,nb_tokens_locked],
    n: [lockup_expiration_date,nb_tokens_locked]
}
```

Example:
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

* `addLockup(address,lockup_expiration_date,nb_tokens_locked)`. Allows whitelist operators to add token lockups manually. Note that: this method should also take care of updating the `end_pointer` if necessary.
* `getLockup(adresss,lockup_entry)` returns `[expiration,count]`
* `processLockups(address,start,end)`. Allows to process / clean the lockup table of the `address` account. This function is useful if a lockup table becomes too big to be processed in one go.

### Investors limit

Some jurisdictions limit the number of investors a private company can have (in the US: max 2000 shareholders among which max 500 can be non-accredited) so we need to implement this limitation. These limit should be updatable.

* `maxInvestors <integer>`. The maximum number of investors that the CSO contract can have. The number of investor must be strictly inferior to `maxInvestors`.
* `maxInvestorsByJurisdiction: {<jurisdiction_id>: <maxValue>...}`. Sets a maximum limit for investors from a specific jurisdiction. `0` means there is `no limit`.

Example:
```
maxInvestorsByJurisdiction = {
   1: 0,
   2: 0,
   3: 500,
   4: 0,
   5: 0,
   6: 0
}
```

#### Associated methods

* `setInvestorLimit(limit)`. Sets the maximum limit of investors for the CSO contract. The maximum cannot be set to a value inferior to the current number of investors.
* `setInvestorLimitForJurisdiction(limit,jurisdiction_id)`. Sets the maximum limit of investors *of one particular jurisdiction* for the CSO contract. The maximum cannot be set to a value inferior to the current number of investors in the jurisdiction.

### Manual contract halting

The `beneficiary` should have the ability to, at his discretion, manually pause the contract to prevent transactions (`buy`,`sell` and `transfer`) during a certain period of time.

* `jurisdictionsHaltUntil: {<jurisdiction_id>: <timestamp>...}`. Defines the time until when trading to and from jurisdictions is halted. `0` means that trading is not halted.

Example:
```
jurisdictionsHaltUntil = {
   1: 0,
   2: 0,
   3: 0,
   4: 0,
   5: 0,
   6: 1594350115
}
```

#### Associated methods

* `halt(expirationTimestamps[],jurisdictions[])` halts the ability to `buy`, `sell` CAFEs as well as the ability to trade to/from `jurisdictions`
* `resume(jurisdictions[])` resume the ability to `buy`, `sell` CAFEs as well as the ability to trade to/from `jurisdictions`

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