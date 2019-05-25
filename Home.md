# Continuous Organization smart-contracts specification

## Abstract

The goal of this wiki is to provide a reference specification for the smart-contracts implementing the continuous financing model described in the [continuous organizations whitepaper](github.com/c-org/whitepaper). The continuous financing model enables organizations to finance themselves in a permission-less and non-dilutive way by continuously issuing tokens called Fair Synthetic Equity (FSE) while aligning stakeholders to their financial success.

## c-org contract specifications

### States

On a high-level, the contract acts as a state machine with 3 states:

<img src="https://raw.githubusercontent.com/wiki/Fairmint/c-org/images/c-org-states.PNG" width="40%">

1. `initialization` state. The default state when the c-org contract is instantiated. In this state, the c-org is initializing and needs to gather a minimum amount of money (`init_goal`) in a given optional deadline (`init_deadline`) to switch to the `running` state.
2. `running` state. The c-org is running and accepting investments using the bonding curve contract model described [in the whitepaper](github.com/c-org/whitepaper). The c-org switches to the `closing` state once the optional `expiration_date` is reached.
3. `closing` state. The c-org is shutting down: investors cannot invest anymore and the `revenue_commitment` of the organization is now used to buy-back FSE holders at the latest issuance price.

### Variables

  1. constant variables. These variables are preset in the contract.
		1. `beneficiary`. The address of the beneficiary organization which receives the investments. Points to the wallet of the organization.
		2. `control`. The address from which the updatable variable can be updated.
		3. `currency`. The address of the token used as reserve in the bonding curve. Points to the DAI contract by default. Use `ETH` if set to `0`.
		4. `jurisdiction`. The address of the digital jurisdiction used to ensure investors are compliant with KYC/AML 
		5. `init_reserve`. The initial number of FSE created at initialization for the `beneficiary`.
		6. `init_goal`. The initial fundraising goal to start the c-org. Defaults to `0` meaning that there is no initial fundraising and the c-org immediately moves to `running` state.
		7. `init_deadline`. The initial fundraising deadline to start the c-org. Defaults to `0` meaning that there is no deadline.
		8. `buy_slope`. The buy slope of the bonding curve. Does not affect the financial model, only the granularity of FSE. Defaults to `0.00001`. 
		9. `investment_reserve`. The investment reserve of the c-org. Defines the percentage of the value invested that is automatically funneled and held into the reserve. Defaults to 10%.
		10. `revenue_commitment`. The revenue commitment of the organization. Defaults to `10%`.
		11. `us_investors`. Are US investors allowed to invest? Defaults to `0`.
		12. `non_accredited_us_investors`. Are non-accredited US investors allowed to invest? Defaults to `0`.
	2. updatable variables. These variables are preset in the contract but can be altered under certain conditions once the contract is deployed.
		1. `expiration_date`. The date at which the c-org enters in closing state. Defaults to `0` meaning that the c-org has no expiration date. `expiration_date` is updatable but (ii) it can only be increased and (ii) it cannot be inferior to 3 years ahead of the current time.
		2. `burn_threshold`. The percentage of the total supply of FSE above which the FSEs minted by the organization are automatically burnt. Defaults to `1` meaning that there is no automatic burn.
  3. calculated variables. These variables are the result of a calculation based on other variables.
		1. `state`. The current state of the contract: [init,run,close]. Unless `init_goal` equals `0`, default is 'init' otherwise default is 'run'. Once `init_goal` is reached within `init_deadline`, `state` changes to `run` until `expiration_date` is reached in which case the state changes to `close`.
		2. `buyback_reserve`. The total amount of value currently locked in the buyback reserve.
		3. `total_supply`. The total outstanding supply of FSE issued.
		4. `burn_bonus`. The marginal sell price increase due to the previous burn of FSEs.
		5. `sell_slope`. The sell slope of the bonding curve. Calculated from the `buyback_reserve` and the `burn_bonus`.
    6. `issuance_price`. The current issuance price for FSE. Equals `(total_supply-init_reserve) x buy_slope`.
    7. `buyback_price`. The current minimum buy-back price. Equals `(total_supply-init_reserve) x sell_slope`

## Methods

	1. `buy()`. Method called to [buy FSE](https://github.com/c-org/whitepaper#buy). 
  2. `sell()`. Method called to [sell FSE](https://github.com/c-org/whitepaper#sell).
	3. `burn()`. Method called to [burn FSE](https://github.com/c-org/whitepaper#burn).
	4. `pay()`. Method called to [pay the organization on-chain](https://github.com/c-org/whitepaper#pay). This is the `payable` method call when a transaction is sent to the c-org contract.

## Compliance

FSE being considered a security token in the US jurisdiction, investors in FSE need to be KYCed and the c-org needs to be able to validate that an investment comes from a KYCed ethereum address. To do that, we plan on using the [TPL standard](https://tplprotocol.org) designed by Open Zeppelin in combination with the [YES token implemented by Wyre](https://blog.sendwyre.com/community-driven-on-chain-compliance-d334e0f5962b), both Wyre and Open Zeppelin recently announced the creation of a [digital jurisdiction](https://etherscan.io/address/0x00000000037790973600b70888431f463bce360d) to enable smart-contract to [identify US citizens who are complying with AML regulations](https://blog.zeppelin.solutions/wyre-zeppelin-f22e85ba9ee2).

The c-org contract will leverage this digital jurisdiction to separate US investors from ROW (Rest Of the World) investors and, if US, the c-org contract will leverage another digital jurisdiction setup by Fairmint to separate accredited US investors from non-accredited US investors.

The c-org contract implements the newest [ERC777 token standard](https://eips.ethereum.org/EIPS/eip-777). A special attention should be given to the implementation of the `tokensReceived` and `tokensToSend` hook functions to prevent any reentrancy attack as was pointed out in the [uniswap code audit](https://medium.com/consensys-diligence/uniswap-audit-b90335ac007).

