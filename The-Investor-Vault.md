# The Investor Vault (`InvestorVaultV2.sol`)

The Investor Vault is the primary entry point for capital into the Service Kernel Framework. It is a secure smart contract designed to pool USDC from investors and deploy it to the [`KernelSmartAccount`](https://github.com/servicecoinrwb/real-yield-dashboard/wiki/The-Kernel-Smart-Account) to generate yield.

---

### Key Functions

The `InvestorVaultV2.sol` contract is responsible for several critical operations:

* **Receiving Deposits:** Securely accepts USDC deposits from whitelisted investor wallets.
* **Minting Shares:** Issues tokenized shares to investors proportional to their stake in the total capital pool. These shares represent a direct claim on the assets within the vault.
* **Tracking Capital:** Transparently accounts for all deposits, withdrawals, and the total value locked (TVL) in the contract.
* **Facilitating Withdrawals:** Allows investors to redeem their shares to withdraw their initial capital plus their portion of any accumulated yield.

### The Investor's Journey

Here is a step-by-step walkthrough of how an investor interacts with the vault:

1.  **Connect & Deposit:** An investor first connects their wallet to the [Real Yield Dashboard](https://github.com/servicecoinrwb/real-yield-dashboard). They then navigate to the deposit section and specify the amount of USDC they wish to invest. Upon confirming the transaction, their USDC is transferred into the `InvestorVault`.

2.  **Receive Vault Shares:** In return for their deposit, the vault automatically mints and sends vault-specific "share" tokens to the investor's wallet. The number of shares received depends on the amount of their deposit relative to the total assets in the vault at that time.

3.  **Earning Yield:** As "Solvers" repay their loans with fees, the profits accumulate in the [`YieldVault`](https://github.com/servicecoinrwb/real-yield-dashboard/wiki/The-Yield-Vault). The DAO periodically sweeps this yield into the `InvestorVault`. This action increases the total value of assets in the `InvestorVault`, making each share worth more than it was before. This is how the value of your investment grows.

4.  **Withdrawal:** When an investor wishes to exit their position, they can initiate a withdrawal from the dashboard. This process involves burning their vault shares. In exchange, the contract returns their proportional slice of the vault's assets—their initial principal plus any realized profits—back to their wallet in USDC.

### For Developers

The source code for this contract can be viewed directly in the repository: [`InvestorVaultV2.sol`](https://github.com/servicecoinrwb/real-yield-dashboard/blob/main/InvestorVaultV2.sol).