

# Collateral Management –Overview

---

## 1. Introduction

Collateral Management is a core banking function used to secure loans and trade finance products by linking customer-owned assets as security.  
This module tracks the lifecycle, valuation, and status of collateral to control credit risk and support recovery actions.

---

## 2. Business Purpose

The Collateral Management module enables the bank to:

* Secure lending and trade exposure  
* Control credit risk  
* Support loan approval decisions  
* Enable collateral release or invocation  
* Track validity and expiry of collateral assets  

---

## 3. Scope of the Model

* Single business table  
* Focused on core collateral attributes  
* Supports loan and trade finance products  

---

## 4. Table Name

**bank_collaterals**

```sql
CREATE TABLE bank_collaterals (
    collateral_id        BIGINT PRIMARY KEY,
    customer_name        TEXT,
    collateral_type      TEXT,
    collateral_value     DECIMAL(18,2),
    pledged_amount       DECIMAL(18,2),
    linked_product       TEXT,
    collateral_status    TEXT,
    expiry_date          DATE,
    remarks              TEXT
);
```
---

## 5. Table Structure


### 5.1 Column Description

| Column Name | Data Type | Description |
|------------|----------|-------------|
| collateral_id | long | Unique identifier for each collateral record |
| customer_name | text area | Name of the customer or organization owning the collateral |
| collateral_type | text area | Type of collateral (PROPERTY, GOLD, FD, SHARES) |
| collateral_value | decimal | Current market value of the collateral |
| pledged_amount | decimal | Amount secured by the bank against the collateral |
| linked_product | text area | Bank product linked to the collateral (LOAN, LC, BG) |
| collateral_status | text area | Current lifecycle status of the collateral |
| expiry_date | date | Validity or expiry date of the collateral |
| remarks | clob | Additional business or legal notes |

---

## 6. Sample Data

| collateral_id | customer_name | collateral_type | collateral_value | pledged_amount | linked_product | collateral_status | expiry_date | remarks |
|---------------|--------------|-----------------|------------------|----------------|----------------|-------------------|-------------|---------|
| 1001 | National Exports Pvt Ltd | PROPERTY | 20000000 | 12000000 | LOAN | PLEDGED | 2030-03-31 | Commercial property in Chennai |
| 1002 | Sri Lakshmi Traders | GOLD | 3500000 | 2500000 | LOAN | PLEDGED | 2028-08-15 | Gold valuation reviewed quarterly |
| 1003 | Zenith Components Ltd | FD | 5000000 | 4000000 | LC | RELEASED | 2027-12-31 | FD released after LC closure |
| 1004 | GreenField Agro | SHARES | 8000000 | 5000000 | BG | INVOKED | 2026-06-30 | Invoked due to BG default |
| 1005 | Orion Tech Solutions | PROPERTY | 15000000 | 9000000 | LOAN | EXPIRED | 2025-01-31 | Revaluation required |

---

## 7. Key Business Concepts

### 7.1 Collateral Value

The market value of the asset provided by the customer.  
Used for risk assessment and margin calculation.

### 7.2 Pledged Amount

The portion of the collateral value that secures the bank’s exposure.  
This represents the loan or trade amount at risk.

**Rule:**

pledged_amount <= collateral_value

---

## 8. Lifecycle Status Definition

Collateral moves through defined lifecycle states that control system behavior and allowed actions.

### 8.1 PLEDGED

* Collateral is actively securing a loan or trade product  
* Bank has control over the asset  
* Lending or trade is allowed  

### 8.2 RELEASED

* Customer obligations are fully met  
* Collateral is returned to the customer  
* No further actions allowed  

### 8.3 INVOKED

* Customer has defaulted  
* Bank has seized the collateral  
* Recovery or legal process initiated  

### 8.4 EXPIRED

* Collateral validity has ended  
* Asset cannot be used until renewed or revalued  
* New lending is blocked  

---

## 9. Lifecycle State Flow

PLEDGED ├── RELEASED ├── INVOKED └── EXPIRED

Once collateral is RELEASED or INVOKED, it cannot transition to another state.

---

## 10. UI Behavior and Actions

| Status | Allowed Actions |
|------|----------------|
| PLEDGED | View, Release, Invoke |
| EXPIRED | View, Revalue |
| RELEASED | View |
| INVOKED | View |

UI actions must be strictly controlled based on the current status.

---

## 11. Core Business Rules

1. Pledged amount must not exceed collateral value  
2. Only PLEDGED collateral can be released or invoked  
3. Expired collateral cannot be used for new exposure  
4. Released or invoked collateral is read-only  

---

## 12. Typical Use Cases

* Loan approval with secured collateral  
* Trade finance risk mitigation  
* Collateral expiry monitoring  
* Default recovery support  

---

## 13. Summary

The Collateral Management module provides a structured and controlled way to manage secured assets in banking systems.  
By tracking valuation, exposure, linkage, and lifecycle status, it ensures risk is managed consistently across loan and trade products.