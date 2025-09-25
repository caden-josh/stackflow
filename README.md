# 📘 StacksFlow Commerce Hub – README

**StacksFlow Commerce Hub** is a **production-grade Bitcoin payment gateway** built on the [Stacks](https://www.stacks.co/) blockchain, designed to streamline **sBTC-based** commerce for businesses. It offers a complete suite of tools for handling **sBTC payments**, including **merchant onboarding**, **automated fee distribution**, **invoice tracking**, **real-time settlement**, and **refund handling**, all while adhering to enterprise-level security and modular design.

---

## 📌 Table of Contents

* [System Overview](#system-overview)
* [Features](#features)
* [Contract Architecture](#contract-architecture)
* [Data Structures](#data-structures)
* [Key Flows](#key-flows)
* [Constants & Errors](#constants--errors)
* [Admin Functions](#admin-functions)
* [Security Considerations](#security-considerations)
* [Future Enhancements](#future-enhancements)

---

## ✅ System Overview

StacksFlow Commerce Hub enables **businesses to integrate sBTC payments** into their commerce systems using a **smart contract-first approach**. It manages everything from **invoice generation to fund settlement**, while ensuring **fee distribution** and **auditability**.

Core stakeholders:

* **Platform Owner**: Sets global parameters like fee rates and fee collectors.
* **Businesses**: Register to accept payments, manage settings, and withdraw earnings.
* **Customers**: Pay invoices and receive refunds if applicable.

---

## 🚀 Features

* 🔐 **Secure Payments**: Verified sBTC transfers with time-locked expiration.
* 🧾 **Invoice Management**: Create and reference structured payment requests.
* 💸 **Automated Fee Distribution**: Platform and business-level fee calculations.
* 📊 **Merchant Dashboards**: Track balances, payments, and stats.
* 🔁 **Refund Mechanism**: Businesses can refund directly from contract-held balances.
* 📡 **Webhook Support (off-chain integration)**: Optional for businesses to get notified.
* 🕵️‍♂️ **Reference-based Tracking**: Enables idempotent payment creation & status lookup.

---

## 🏗 Contract Architecture

### Key Modules

| Component            | Description                                                                  |
| -------------------- | ---------------------------------------------------------------------------- |
| `businesses`         | Registry for merchant information and fee settings.                          |
| `payments`           | Invoice ledger with statuses: `pending`, `completed`, `expired`, `refunded`. |
| `payment-references` | Ensures reference-id uniqueness for idempotent invoice creation.             |
| `business-balances`  | Accumulated balances post-fee, available for withdrawal.                     |
| `platform-fee`       | Global fee rate (basis points).                                              |
| `fee-collector`      | Platform earnings destination.                                               |

### Contract Interactions

The smart contract relies on an external **sBTC token contract**, assumed to follow the standard SIP-010 interface:

```clarity
'ST1F7QA2MDF17S807EPA36TSS8AMEFY4KA9TVGWXT.sbtc-token
```

You must update this address to match your deployment environment.

---

## 🧩 Data Structures

### Business Struct

```clarity
{
  name: string-ascii(64),
  webhook-url: optional(string-ascii(256)),
  fee-rate: uint, ;; in basis points (1% = 100)
  is-active: bool,
  total-processed: uint,
  registration-block: uint,
}
```

### Payment Struct

```clarity
{
  business: principal,
  customer: optional principal,
  amount: uint,
  description: string-ascii(256),
  reference-id: string-ascii(64),
  status: string-ascii(16), ;; pending, completed, expired, refunded
  created-at: uint,
  expires-at: uint,
  processed-at: optional uint,
  processor: optional principal,
}
```

---

## 🔄 Key Flows

### 1. **Business Registration**

```clarity
(register-business name webhook-url)
```

* Only unregistered principals can call this.
* Sets initial fee to 0%.
* Activates the merchant account.

---

### 2. **Invoice Creation**

```clarity
(create-payment amount description reference-id expires-in-blocks)
```

* Generates a `payment-id`.
* Prevents duplicate `reference-id` within the same business.
* Payment expires after specified blocks (max 4320 ~30 days).

---

### 3. **Invoice Payment**

```clarity
(pay-invoice payment-id)
```

* Transfers `amount` of sBTC from customer to contract.
* Fees (platform + business) are deducted.
* Net amount credited to business balance.
* Platform fee transferred directly to collector.
* Payment marked as `completed`.

---

### 4. **Withdrawal**

```clarity
(withdraw-balance amount)
```

* Transfers sBTC from contract to business.
* Enforced by balance checks.

---

### 5. **Refund**

```clarity
(refund-payment payment-id)
```

* Only allowed if payment is in `completed` status.
* Refunds the full amount to the customer.
* Deducts refunded amount from business balance.
* Marks payment as `refunded`.

---

## ⚙️ Admin Functions

| Function                               | Description                        |
| -------------------------------------- | ---------------------------------- |
| `set-platform-fee(uint)`               | Set global platform fee (max 10%). |
| `set-fee-collector(principal)`         | Update fee collector address.      |
| Access restricted to `CONTRACT_OWNER`. |                                    |

---

## 🚫 Constants & Errors

### Constants

```clarity
CONTRACT_OWNER         ;; tx-sender at deployment
platform-fee-basis-points ;; default u100 = 1%
```

### Error Codes

| Code | Meaning                 |
| ---- | ----------------------- |
| 100  | Unauthorized            |
| 101  | Invalid amount          |
| 102  | Payment not found       |
| 103  | Already processed       |
| 104  | Payment expired         |
| 105  | Insufficient balance    |
| 106  | Business not registered |
| 107  | Invalid signature       |

---

## 🔐 Security Considerations

* ✅ **Balance Segregation**: Funds for businesses are tracked and isolated.
* ⏳ **Time-Locked Invoices**: Prevent stale invoices from being paid.
* 🔁 **Idempotency**: Duplicate invoice references prevented per business.
* 🧾 **On-chain Auditability**: Every payment and fee is traceable.
* 🔐 **Authorization**: Only businesses can refund their own payments.

---

## 📈 Future Enhancements

* 🔄 **Recurring Payments** via subscription logic.
* 🧾 **Partial Refunds** and custom refund amounts.
* 📬 **Webhook Emissions (off-chain)** for payment updates.
* 📱 **Frontend SDK** for seamless integration into merchant platforms.
* 📦 **Batch Withdrawal or Payment Grouping** for gas optimization.

---

## 🧪 Testing & Deployment Notes

* Test on [Stacks Testnet](https://explorer.hiro.so/testnet) using mock sBTC contracts.
* Replace `'ST1F7QA2MDF17S807EPA36TSS8AMEFY4KA9TVGWXT.sbtc-token` with your actual deployed SIP-010 sBTC token contract.
* Ensure contract is deployed by the `CONTRACT_OWNER` (as defined at deployment via `tx-sender`).

---

## 🛠 Tooling Recommendations

* [Clarinet](https://docs.stacks.co/write-smart-contracts/clarinet/overview) for local testing and unit tests.
* [Hiro Explorer](https://explorer.stacks.co) to view contract state on-chain.
* [Stacks.js](https://github.com/stacks-js/stacks.js) for frontend integration.

---

## 📫 Contact

For integration support, commercial deployment, or audits, reach out to the StacksFlow team or open a GitHub issue in your project repo.
