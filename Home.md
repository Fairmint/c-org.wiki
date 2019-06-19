# Continuous Organization smart-contracts specification

## Abstract

The goal of this wiki is to provide a reference specification for the smart-contract(s) implementing the continuous financing model described in the [continuous organizations whitepaper](https://github.com/c-org/whitepaper). The continuous financing model enables organizations to finance themselves in a permission-less and non-dilutive way by continuously issuing tokens called FSE while aligning stakeholders to their financial success.

## c-org contract specifications

### A. States

On a high-level, the contract acts as a state machine with 3 states:

1. `initialization` state. The default state when the c-org contract is instantiated. In this state, the c-org is initializing and needs to gather a minimum amount of money (`init_goal`) in a given optional deadline (`init_deadline`) to switch to the `running` state.
2. `running` state. The c-org is running and accepting investments using the bonding curve contract model described [in the whitepaper](https://github.com/c-org/whitepaper).
3. `closing` state. The c-org closing, paying out every FSE holder and not accepting investments anymore.

To close the c-org, the `beneficiary` needs to escrow the `exit_fee` and call the `close()` function.

### B. Structures

1. `LockedFSE`. Describe a locked FSE (FSE can have a lock-up period depending on the investor's juridiction and accredited status). It is a singly linked list with all the locked FSE purchased by an investor.
```
Struct LockedFSE :
	expiration: timestamp
	val: int128
	next: timestamp
```
2. `Investor`. Describe an investor. The tail of the `LockedFSE` chained list is saved in the `tail` variable and the number of locked FSE is reflected in the `nb_locked` variable. An investor has a `type` attribute which characterizes the investor's legal profile. `type` should be interpreted and manipulated as a bit array.
	* `bit1`. Is the investor accredited? 
	* `bit2`. Is the investor part of ROW?
	* `bit3`. Is the investor a US citizen?
```
Struct Investor :
	sender: address
	spendable: wei_value
	type: int128
	locked: map(timestamp, LockedFSE)
	tail: timestamp
	nb_locked: int128
```
3. `investors`. A map with all investors using their address as a key.
4. `init_investors`. A map with all investors in `init` state using `address` as a key and `amount` as value. This structure's purpose is to make sure that only investors can withdraw their money if `init_goal` is not reached before `init_deadline`.
5. `authorized_transfers`. boolean matrix describing the allowed token transfers between investors `type`. It is a square matrix of order `n` with `n` being the number of different types of investors. This structure is updatable.
6. `lockup_period`. Array of integers describing the lock-up periods per investor type. The array index is the investor `type` and the value is the lock-up period. This structure is updatable.

### C. Variables

#### C.1 constant variables

These variables are preset in the contract.

1. `beneficiary`. The address of the beneficiary organization which receives the investments. Points to the wallet of the organization.
2. `control`. The address from which the updatable variables (see below) can be updated.
3. `currency`. The address of the token used as reserve in the bonding curve. Points to the DAI contract by default. Use `ETH` if `0`.
4. `init_reserve`. The initial number of FSE created at initialization for the `beneficiary`. *Important*: These tokens can only be transfered during the `initialization` state or after the `init_lockup` has expired.
5. `init_lockup`. The minimum lock-up period for FSE in the `init_reserve`. *Important*: All FSE from the `init_reserve` transfered from the `beneficiary` to any address while in `initialization` state are automatically locked-up for `init_lockup`.
6. `init_goal`. The initial fundraising goal (*expressed in FSE*) to start the c-org. Defaults to `0` meaning that there is no initial fundraising and the c-org immediately moves to `running` state.
7. `init_deadline`. The initial fundraising deadline to start the c-org. Defaults to `0` meaning that there is no deadline.
8. `buy_slope`. The buy slope of the bonding curve. Does not affect the financial model, only the granularity of FSE. Defaults to `0.00001`. 
9. `investment_reserve`. The investment reserve of the c-org. Defines the percentage of the value invested that is automatically funneled and held into the `buyback_reserve`. Defaults to 10%.
10. `revenue_commitment`. The revenue commitment of the organization. Defaults to `10%`.
11. `min_investment`. The minimum investment accepted. Defaults to `100`.

#### C.2 updatable variables.

These variables are preset in the contract but can be altered under certain conditions once the contract is deployed. The variables can be updated using the `control` address. We highly recommend that this `control` address be a multisig to prevent unilateral modification of these variables.

1. `burn_threshold`. The percentage of the total supply of FSE above which the FSEs minted by the organization are automatically burnt. Defaults to `1` meaning that there is no automatic burn.
2. `jurisdiction`. The address of the [digital jurisdiction](https://blog.zeppelin.solutions/wyre-zeppelin-f22e85ba9ee2) used to verify investors compliance with KYC/AML laws.
3. `accreditation`. The address of the digital jurisdiction used to verify US investors accreditation status. Important: This digital jurisdiction does not exists yet and needs to be setup.
4. `us_investors`. Are US investors allowed to invest? Defaults to `0` ('no').
5. `non_accredited_us_investors`. Are non-accredited US investors allowed to invest? Defaults to `0` ('no').
6. `fee`. The fee collected each time new FSE are issued. Defaults to `0%`.
7. `fee_collector`. The address where fees are sent.

#### C.3 calculated variables.

These variables are the result of a calculation based on other variables.

1. `state`. The current state of the contract: `0`=`init`, `1`=`run`, `2`=`close`. Unless `init_goal` equals `0`, default is `init` otherwise default is `run`. Once `init_goal` is reached within `init_deadline`, `state` changes to `run`. Finally `state` switches to `close` when `exit_fee` is paid.
2. `buyback_reserve`. The total amount of value currently locked in the buyback reserve.
3. `total_supply`. The total outstanding supply of FSE issued, including the pre-minted FSEs (see `init_reserve`) but *excluding* burnt FSEs (see `burnt_supply`).
4. `burnt_supply`. The total number of FSE burnt.
5. `sell_slope`. The sell slope of the bonding curve. Defaults to `0`. Recalculated after each call of the `buy()` function.
6. `issuance_price`. The current issuance price for FSE. Equals `(total_supply + burnt_supply - init_reserve) x buy_slope`.
7. `buyback_price`. The current minimum buy-back price. Equals `(total_supply + burnt_supply - init_reserve) x sell_slope`

## D. Methods

### D.1 buy(amount, minimum)

Method called to [buy FSE](https://github.com/c-org/whitepaper#buy). When `buy()` is called:

#### D.1.a state = `init`

When in `init` state, every investor receives tokens for the same price until `init_goal` is reached or `init_deadline` is passed. In `init` state, the `minimum` parameter is ignored. `beneficiary` is prohibited to buy FSE in `init` state.

1. If investor is `beneficiary` or if investor is not allowed to buy FSE (see compliance below), then the function exits.
2. If `amount < min_investment`, then the function exits.
3. If `total_supply - init_reserve >= init_goal`, then the function exits.
4. If `init_deadline` is not `0` and `init_deadline` is passed, then the function exits.
5. Add `x` to the investor's balance with `x=init_goal*2*amount/(buy_slope*init_goal^2)`.
6. Increase `total_supply` with `x` new FSEs.
7. Add `amount` to the `buyback_reserve`.
8. Save investor's total investment in `init_investors[address]+=amount`.
9. If `total_supply - init_reserve >= init_goal`, then:
    1. `state=run`.
    2. send `buyback_reserve*(1-investment_reserve)*(1-fee)` to the `beneficiary`
    3. send `buyback_reserve*(1-investment_reserve)*fee` to the `fee_collector`
    4. update `buyback_reserve = investment_reserve * buyback_reserve`
    5. initialize `sell_slope` with `sell_slope=(2*buyback_reserve)/((total_supply-init_reserve)^2)`.

#### D.1.b state = `run`

1. If the investor is not allowed to buy FSE (see compliance), then the function exits.
2. If `amount < min_investment`, then the function exits.
3. If `init_goal!=0 && sell_slope == 0`, then the function exits.
4. Calculate the number of FSE `x` that the investor should receive for his investment with `x=sqrt((2*amount/sell_slope)+(total_supply+burnt_supply-init_reserve)^2)-(total_supply+burnt_supply-init_reserve)`.
5. If `x < minimum` then the call fails. This is a protection against large price movements and front-running attacks.
6. Add `x` FSEs to the investor's balance.
7. Increase `total_supply` with `x` new FSEs.
8. If the investor is the `beneficiary`, then:
    1. if `(x+investor_balance)/(total_supply+burnt_supply) >= burn_threshold` then `burn((x+investor_balance)-(burn_threshold*(total_supply+burnt_supply))` is called.
    2. the full `amount` is added to the `buyback_reserve`.
    3. update the `sell_slope` with `sell_slope=(2*buyback_reserve)/((2*amount/buy_slope)+(total_supply+burnt_supply-init_reserve)^2)`.
9. If the investor is not the `beneficiary`, then:
    1. `investment_reserve*amount` is being added to the `buyback_reserve`
    2. `(1-investment_reserve)*amount*(1-fee)` is being transfered to `beneficiary`.
    3. `(1-investment_reserve)*amount*fee` is being sent to `fee_collector`

#### D.1.b state = `close`

The `buy()` functions fails in `close` state.

### D.2 sell(amount, minimum)

Method called to [sell FSE](https://github.com/c-org/whitepaper#sell). When `sell()` is called:

#### D.2.a state = `init`

In `init` state, the `minimum` parameter is ignored.

1. If `init_investors[address]` does not exits, then the function exits. Prevents the receivers of free FSE from `init_reserve` to sell them at this time.
2. If `init_investors[address]<amount` then the call fails. Prevents the receivers of free FSE from `init_reserve` to sell them at this time.
3. `amount` is being substracted from the investor's balance.
4. The investor receives `x` collateral value from the `buyback_reserve` with `x=amount*buyback_reserve/(total_supply-init_reserve)`.
5. Save investor's total withdrawal in `init_investors[address]-=amount`.
6. The `total_supply` is decreased of `amount` FSEs.

#### D.2.b state = `run`

1. If `init_goal!=0 && sell_slope == 0`, then the function exits.
2. Update investor's spendable balance with `updateSpendableBalance()`
3. The collateral value `x` that the investor should receive from the buyback reserve is calculated with `x=(total_supply+burnt_supply-init_reserve)*amount*sell_slope-((sell_slope*amount^2)/2)+(sell_slope*amount*burn_fse^2)/(2*(total_supply-init_reserve))`.
4. If `x < minimum` then the call fails.
5. The investor receives `x` collateral value from the buyback reserve
6. `amount` is being substracted from the investor's spendable balance if it is superior or equal to `amount`. Otherwise the call fails.
7. Substract `amount` FSEs from `total_supply` to remove the sold FSEs from the outstanding supply.

##### updateSpendableBalance()

1. If `state!=close`, then loop through the investor's `lockedFSE` to update the investor's `spendable` amount.
2. If `state==close`, then make every locked FSE of the investor's spendable.

#### D.2.c state = `close`

In `close` state, the `minimum` parameter is ignored.

1. If `state == 'init'` then the function exits.
2. Update investor's spendable balance with `updateSpendableBalance()`
3. `amount` is being substracted from the investor's balance if it is superior or equal to `amount`. Otherwise the call fails.
4. The investor receives `x` collateral value from the buyback reserve with `x=buyback_reserve*amount/total_supply`.
5. Substract `amount` FSEs from `total_supply` to remove the sold FSEs from the outstanding supply.

### D.3 burn(amount)

Method called to [burn FSE](https://github.com/c-org/whitepaper#burn). When `burn()` is called:

1. If `state != 'run'` then the function exits.
2. Burn `amount` FSEs by adding `amount` to `burnt_supply`.

### D.4 pay(amount)

Method called to [pay the organization on-chain](https://github.com/c-org/whitepaper#pay). This is the `payable` method call when a transaction is sent to the c-org contract. When `pay()` is called:

1. If `state != 'run'` then the function exits.
2. `revenue_commitment*amount` is being added to the `buyback_reserve` and `(1-revenue_commitment)*amount` is being transfered to the `beneficiary`.
3. Update the `sell_slope` with `sell_slope=(2*buyback_reserve)/((2*revenue_commitment*amount/buy_slope)+(total_supply+burnt_supply-init_reserve)^2)`.
4. `x` FSEs are added to the `beneficiary`'s balance with `x=sqrt((2*revenue_commitment*amount/sell_slope)+(total_supply+burnt_supply-init_reserve)^2)-(total_supply+burnt_supply-init_reserve)`
5. If `(x+investor_balance)/(total_supply+burnt_supply) >= burn_threshold` then `burn((x+investor_balance)-(burn_threshold*(total_supply+burnt_supply))` is called.
6. The `total_supply` is increased with `x` new FSEs.

### D.5 close(exit_fee)

Method called to close the c-org contract. To close the c-org contract, the `beneficiary` needs to pay an `exit_fee >= (total_supply * issuance_price) - buyback_reserve`.

1. If `state != 'run'` then the function exits.
2. If `exit_fee < (total_supply * issuance_price) - buyback_reserve` then the function exits.
3. `state = 'close'`.
4. `buyback_reserve += exit_fee`.

## E. Compliance

Issuers of FSE may want to KYC investors so the c-org contract needs to be able to validate that an investment comes from a KYCed ethereum address. To do that, we plan on using the [TPL standard](https://tplprotocol.org) designed by Open Zeppelin in combination with the [YES token implemented by Wyre](https://blog.sendwyre.com/community-driven-on-chain-compliance-d334e0f5962b), both Wyre and Open Zeppelin recently announced the creation of a [digital jurisdiction](https://etherscan.io/address/0x00000000037790973600b70888431f463bce360d) to enable smart-contract to [identify US citizens who are complying with AML regulations](https://blog.zeppelin.solutions/wyre-zeppelin-f22e85ba9ee2).

The c-org contract will leverage this digital jurisdiction to identify US investors and, depending on the issuer's needs, the c-org contract will leverage another digital jurisdiction setup by Fairmint that can identify accredited investors. The variables related to compliance are updatable.

The c-org contract implements the newest [ERC777 token standard](https://eips.ethereum.org/EIPS/eip-777). A special attention should be given to the implementation of the `tokensReceived` and `tokensToSend` hook functions to prevent any reentrancy attack as was pointed out in the [uniswap code audit](https://medium.com/consensys-diligence/uniswap-audit-b90335ac007).

## F. Important disclaimer

The c-org contract is highly sensitive due to the funds it holds in its reserve and due to the potential number of investors it coordinates. Fairmint is committed to provide the community with c-org contracts of the highest quality and providing the highest security. It is expected that other contracts respecting the below specification will be developed by third-parties. If you are a developer developing a c-org contract on any blockchain, please get in touch with us to make sure we DO NOT release buggy or deceptive contracts on the market. Likewise, if you are a user of a contract not developed or not audited techically, economically and legally by Fairmint, please be very cautious as you might put your money and the money of your investors at risk. Obviously, Fairmint offers no warranty and is not responsible nor liable for any of the contracts implementing this specification. Use them at your own risk.