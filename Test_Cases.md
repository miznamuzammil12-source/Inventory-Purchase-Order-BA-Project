# Test Cases

| Test Case ID | Test Scenario | Test Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-01 | User login | Enter valid email and password | User should login successfully based on role | Pass |
| TC-02 | Add product | Enter valid product details and save | Product should be created successfully | Pass |
| TC-03 | Update product | Edit product details and save | Product details should be updated | Pass |
| TC-04 | Update stock | Enter stock adjustment quantity | Stock quantity should update successfully | Pass |
| TC-05 | Low-stock alert | Reduce stock below reorder level | Product should appear in low-stock alert list | Pass |
| TC-06 | Create purchase request | Create request from low-stock item | Purchase request should be created | Pass |
| TC-07 | Approve purchase order | Manager approves pending PO | PO status should change to Approved | Pass |
| TC-08 | Reject purchase order | Manager rejects pending PO | PO status should change to Rejected | Pass |
| TC-09 | Send PO to supplier | Send approved PO | PO status should change to Sent to Supplier | Pass |
| TC-10 | Supplier confirmation | Supplier confirms availability | PO status should update successfully | Pass |
| TC-11 | Receive goods | Enter received quantity for PO | Goods receipt should be saved | Pass |
| TC-12 | Stock update after receiving | Save goods receipt | Stock quantity should increase correctly | Pass |
| TC-13 | Manage supplier | Add or update supplier details | Supplier record should be saved | Pass |
| TC-14 | Generate inventory report | Select date/category filter | Inventory report should be displayed | Pass |
| TC-15 | Manage users | Admin creates user and assigns role | User should be created with correct access | Pass |
