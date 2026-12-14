# Correcting Late Manufacturing Cost Postings: Beyond the P&L Adjustment

*ERP Financial Processes · Manufacturing Costing · Period Cut-off · Financial Reconciliation · Solution Design*

## 1. Context

A manufactured part was received into inventory in one accounting period, subsequently issued to a Sales Order, and sold in the following period.

However, the manufacturing cost was not assigned to the finished goods until a third accounting period.

The ERP's retrospective costing mechanism updated the historical transactions, but the resulting Cost of Sales (CoS) was posted to the later period rather than the period in which the corresponding sales revenue had been recognised.

The business requirement was to correct the CoS recognition period without reversing or recalculating the manufacturing cost.

## 2. Reconstructing the Actual and Expected Cost Flow

I first reconstructed the underlying cost flow, distinguishing the Manufacturing Project, inventory and Sales Order as separate business objects and stages of financial recognition.

**Manufacturing Project WIP → Finished Goods Inventory → Sales Order WIP → Cost of Sales**

Finished goods costing establishes the manufacturing batch cost, whereas CoS represents the financial recognition of that cost against the corresponding sale.

### Actual vs. Expected State

![Expected vs. actual cost recognition across three periods](images/late_costing_flow.png)

| Period | Business Event | Expected Financial Impact | Actual Financial Impact |
|---|---|---|---|
| Month 1 | Manufactured part received into stock | Cost transferred from Project WIP to Finished Goods Inventory | Cost remained in Manufacturing Project WIP |
| Month 2 | Part issued and Sales Order invoiced | Cost transferred through Inventory and Sales Order WIP to CoS, matching the sales revenue | Revenue recognised without the corresponding CoS |
| Month 3 | Delayed finished goods costing and retrospective cost refresh | No additional CoS for the original sale | Manufacturing batch cost established and resulting CoS posted to Month 3 |

The cost amount itself was not identified as incorrect. The discrepancy concerned when and where its financial impact had been recognised.

## 3. Identifying the Financial Discrepancies

By comparing the actual and expected financial states, I identified two distinct issues.

### Balance Sheet Misclassification — Month 1

- Finished Goods Inventory was understated.
- Manufacturing Project WIP was overstated.

This represented a misclassification between asset accounts rather than a P&L discrepancy.

### Cost Recognition and Period Cut-off — Months 2 and 3

- Month 2 CoS was understated and gross profit was overstated.
- Month 3 CoS was overstated and gross profit was understated.
- Month 2 closing Manufacturing Project WIP was overstated, assuming the relevant manufacturing costs remained in that account.

As the manufactured part had already been issued and sold by the end of Month 2, the corresponding Inventory and Sales Order WIP movements would have offset each other had the original process been executed correctly.

This helped distinguish the balances requiring correction from the intermediate cost movements that did not need to be recreated.

## 4. Deriving the Accounting Correction

Based on the difference between the actual and expected financial states, I proposed reversing the net financial impact of the late cost posting in Month 3 and recognising the cost in Month 2.

| Posting Period | Debit | Credit |
|---|---|---|
| Month 3 | Manufacturing Project WIP | Sales Order CoS |
| Month 2 | Sales Order CoS | Manufacturing Project WIP |

The proposed entries would correct both the CoS recognition period and the overstated Month 2 closing WIP balance, subject to validation of the actual net GL movements and confirmation of the relevant posting periods.

### System Implementation

A colleague suggested using the ERP's nominal reversing journal functionality, which automatically generates a corresponding journal with opposite debit and credit entries in a different accounting period.

This provided a more efficient implementation mechanism without changing the underlying accounting treatment.

### Why the Offsetting Account Matters

During the solution discussion, it was suggested that any suitable balance sheet account could be used as the offset, with a suspense account given as an example.

While this could correct CoS in both periods, I raised a concern about treating the offsetting accounts as interchangeable. Using an unrelated balance sheet account could leave Manufacturing Project WIP overstated at the end of Month 2, with the discrepancy offset elsewhere on the balance sheet.

I considered Manufacturing Project WIP the more logically aligned account because it was part of the original cost flow and represented a balance requiring correction. However, the reconciliation implications of posting a nominal journal to a WIP account also needed to be considered.

**The selection of the correcting accounts should be driven by the underlying financial movements and reconciliation requirements, not simply by the ability to balance a journal.**

## 5. Reporting and Reconciliation Implications

Correcting the nominal ledger does not necessarily change every related report within the ERP.

The ERP provides two margin reports with different reporting bases:

| Reporting Basis | Treatment of Cost of Sales |
|---|---|
| Invoice-based margin | Reflects CoS at the time of invoicing, excluding subsequent nominal journal adjustments |
| Adjusted margin | Incorporates subsequent financial adjustments to CoS, including nominal journals |

The proposed reversing journal would therefore leave the original invoice-based margin unchanged, while its impact would be reflected in the adjusted margin report.

Differences between the two reports are not necessarily data inconsistencies or evidence that the journal has failed.

Validation should use the appropriate reporting basis and assess whether the corrected account balances can be reconciled across the nominal ledger, underlying subledgers and integrated accounting system.

## 6. Finance Ownership, Root Cause and Prevention

### Adjustment Scope

Whether the Month 1 Inventory and Manufacturing Project WIP misclassification required a separate retrospective adjustment was left to the customer's Finance team.

Correcting the CoS recognition period did not necessarily require reopening every historical period affected by the original costing delay.

### Root Cause and Prevention

The immediate cause was the delay between physical receipt and the assignment of the manufacturing batch cost, compounded by the costing transaction being posted to an incorrect accounting period.

Timely finished goods costing, ideally before downstream stock issues and sales transactions, together with verification of the correct posting period, is important for maintaining accurate inventory valuation and cost recognition while minimising retrospective adjustments.

## 7. Reusable Principle — Reconstruct Before Correcting

My approach to resolving complex enterprise system issues is to establish both what actually happened and what should have happened before determining how to correct the discrepancy.

1. **Reconstruct the actual state** — establish the business events, transaction sequence and system behaviour.
2. **Establish the expected state** — determine what should have happened based on the correct business process and financial logic.
3. **Identify the discrepancies** — establish what needs to change and what should remain unchanged.
4. **Derive the corrective action** — design the correction around the identified discrepancies before selecting the system functionality.
5. **Establish the validation criteria** — assess the corrected state against the expected business and financial outcome.

**The expected state serves as both the foundation for solution design and the benchmark for validating the correction.**

The objective is to restore the intended business and financial state with accuracy and traceability, rather than merely eliminate the most visible symptom.

---

**Related:** [Correcting a Sales Order Raised Against the Wrong Customer](case_wrong_customer_invoiced_order.md) — correcting a posted transaction across periods · [Integration Scoping Checklist](integration_scoping_checklist.md) — §7 Failure Semantics (corrections that cross an interface)

*Case status: Financial impact analysis and proposed solution assessment. Final account selection, implementation and post-adjustment validation remain subject to Finance confirmation.*