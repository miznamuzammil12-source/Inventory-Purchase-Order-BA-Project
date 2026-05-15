# Risk Analysis

| Risk ID | Risk Description | Impact | Probability | Mitigation Strategy |
|---|---|---|---|---|
| R-01 | Stock quantity is entered incorrectly | High | Medium | Add validation and stock movement history |
| R-02 | Low-stock alerts are missed | High | Medium | Show dashboard alerts and send notifications |
| R-03 | Purchase order is approved late | Medium | Medium | Notify manager about pending approvals |
| R-04 | Supplier cannot deliver requested goods | Medium | Medium | Allow alternate supplier selection |
| R-05 | Goods received quantity does not match PO | High | Medium | Add goods verification step before stock update |
| R-06 | Unauthorized stock changes | High | Low | Use role-based access control |
| R-07 | Reports show inaccurate stock data | Medium | Low | Use centralized stock database and audit logs |
| R-08 | Duplicate product records are created | Medium | Medium | Add product name/SKU duplicate validation |
| R-09 | Supplier contact details are outdated | Medium | Medium | Allow admin to regularly update supplier records |
| R-10 | System downtime delays stock updates | High | Low | Use backup and maintenance plan |

## Overall Risk Summary
The highest risks are incorrect stock updates, missed low-stock alerts, delayed approvals, and goods receiving mismatches. These risks can be reduced through validation, alerts, audit history, role-based access, and proper approval workflow.
