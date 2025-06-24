# The Kernel Smart Account (`KernelSmartAccountV8.sol`)

The Kernel Smart Account is the central logic and operational hub of the Service Kernel Framework. If the [`InvestorVault`](https://github.com/servicecoinrwb/real-yield-dashboard/wiki/The-Investor-Vault) is the heart of the system, the Kernel is the brain. It is a DAO-controlled smart contract that directs the flow of capital and ensures the system operates according to the rules set by governance.

---

### Core Responsibilities

The Kernel Smart Account has several key responsibilities, all of which are managed and authorized by the DAO:

* **Capital Disbursement:** It is the only entity authorized to pull funds from the `InvestorVault` to provide working capital loans to approved "Solvers."
* **Loan Management:** It actively tracks the terms, status, and repayment schedule for every loan disbursed to Solvers.
* **Yield Routing:** Upon loan repayment, it intelligently routes the funds. The principal amount is returned to the `InvestorVault` to be redeployed, while the profit (the "real yield") is sent to the [`YieldVault`](https://github.com/servicecoinrwb/real-yield-dashboard/wiki/The-Yield-Vault).
* **DAO Governance:** It acts as the enforcement arm of the DAO. All major functions—like approving a new Solver or setting loan terms—can only be executed through DAO-approved transactions.

### Operational Workflow

The Kernel follows a precise, auditable workflow for every loan cycle:

1.  **Solver Approval:** The DAO first performs due diligence on a service provider ("Solver"). Once approved, the DAO passes a transaction that whitelists the Solver's address and sets their credit limit within the Kernel Smart Account.

2.  **Loan Disbursement:** The Solver can then request a loan up to their approved credit limit. The Kernel verifies this request and disburses the USDC from the `InvestorVault` directly to the Solver's wallet.

3.  **Loan Repayment:** After completing their work and earning revenue, the Solver repays the loan plus a small fee directly to the Kernel Smart Account.

4.  **Fund Routing:** Upon receiving the repayment, the Kernel automatically splits the funds:
    * The original principal amount is sent back to the `InvestorVault`.
    * The additional fee (the profit) is sent to the `YieldVault`, where it is held for future distribution.

### For Developers

The source code for this contract can be viewed directly in the repository: [`KernelSmartAccountV8.sol`](https://github.com/servicecoinrwb/real-yield-dashboard/blob/main/KernelSmartAccountV8.sol).