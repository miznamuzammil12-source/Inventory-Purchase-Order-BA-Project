# User Stories

## Inventory Staff User Stories

### User Story 1: Add Product
As an inventory staff member, I want to add new products so that the system has updated inventory records.

**Acceptance Criteria:**
- Staff can enter product name, category, unit price, and reorder level.
- System validates required fields.
- Product is saved successfully.

---

### User Story 2: Update Stock
As an inventory staff member, I want to update stock quantity so that inventory records remain accurate.

**Acceptance Criteria:**
- Staff can increase or decrease stock quantity.
- System saves stock movement history.
- Updated quantity appears on the dashboard.

---

### User Story 3: View Low Stock Alerts
As an inventory staff member, I want to view low-stock alerts so that I can request new stock on time.

**Acceptance Criteria:**
- System compares current stock with reorder level.
- Low-stock products are highlighted.
- Staff can create a purchase request from the alert.

---

### User Story 4: Receive Goods
As an inventory staff member, I want to record received goods so that stock levels are updated correctly.

**Acceptance Criteria:**
- Staff can select a purchase order.
- Staff can enter received quantity and remarks.
- System updates stock quantity after saving.

---

## Purchase Manager User Stories

### User Story 5: Review Purchase Request
As a purchase manager, I want to review purchase requests so that I can control purchasing decisions.

**Acceptance Criteria:**
- Manager can view pending purchase requests.
- Manager can approve or reject requests.
- System updates request status.

---

### User Story 6: Create Purchase Order
As a purchase manager, I want to create purchase orders so that suppliers can provide required products.

**Acceptance Criteria:**
- Manager can select supplier and products.
- System calculates total amount.
- Purchase order is saved successfully.

---

### User Story 7: Track Purchase Order
As a purchase manager, I want to track purchase order status so that I know whether goods are received.

**Acceptance Criteria:**
- Manager can view PO status.
- Status can be Draft, Pending Approval, Approved, Sent, Partially Received, Received, or Closed.
- Manager can filter POs by supplier and date.

---

### User Story 8: Generate Reports
As a purchase manager, I want to generate inventory and purchase reports so that I can monitor business operations.

**Acceptance Criteria:**
- Manager can filter reports by date, category, and supplier.
- Reports show stock level, low-stock items, and PO summary.
- Reports can be viewed in table format.

---

## Supplier User Stories

### User Story 9: Confirm Purchase Order
As a supplier, I want to confirm purchase order availability so that the business knows whether goods can be supplied.

**Acceptance Criteria:**
- Supplier can view purchase order details.
- Supplier can confirm availability.
- System updates PO status.

---

## Admin User Stories

### User Story 10: Manage Suppliers
As an admin, I want to manage supplier records so that purchase orders are sent to correct suppliers.

**Acceptance Criteria:**
- Admin can add, update, and deactivate suppliers.
- Supplier name, email, phone, and address are saved.
- Supplier appears in purchase order creation form.

---

### User Story 11: Manage Users
As an admin, I want to manage system users so that employees have correct access.

**Acceptance Criteria:**
- Admin can create and update users.
- Admin can assign roles.
- System restricts access based on role.
