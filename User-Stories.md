### POS Application Data Model

This document explains how the application will operate.

---

#### **User Stories**

- **As an employee**, I need to log in to use the app.
- **As a bartender**, I need to enter food and drinks to take an order.
- **As a cook**, I need the orders displayed in order to make the food.
- **As a cook**, I need to mark an order complete.
- **As a business owner/manager**, I need user logs to keep track of what my employees do.
- **As a business owner/manager**, I need debug logs to report issues to the creator/contributors of the project.
- **As a business owner**, I need to keep track of inventory.
- **As a business owner**, I need to keep track of employee clocked time.

---

#### **Workflow Summaries**

1. **Login**:
   - **Steps**:
     - User selects profile.
     - User enters PIN.
     - Server authenticates the user.
   - **Outcome**: The user is granted access if the correct PIN is provided for the selected profile.

2. **Orders**:
   - **Steps**:
     - User clicks a menu item button.
     - The client sends the associated data to the server.
     - The server adds the data to the order’s list.
     - User clicks the "Close Tab" button.
     - The server logs and archives the order.
   - **Outcome**: Active orders are maintained until closed.

3. **Kitchen Display**:
   - **Steps**:
     - The server receives an order.
     - The server pushes the information to the respective station’s client.
     - The station displays the respective information.
     - Orders are displayed in the order they arrive.
     - Cook marks the order as complete using an input device.
   - **Outcome**: Orders are prepared and marked complete when finished.

4. **Logs**:
   - **Steps**:
     - Actions (e.g., user login, order item addition/removal) are recorded in the log database.
     - The database organizes logs for easy searching.
   - **Outcome**: Comprehensive logs ensure accountability and facilitate troubleshooting.

5. **Inventory Management**:
   - **Steps**:
     - Items added/removed from an order adjust inventory counts.
   - **Outcome**: Real-time inventory tracking ensures stock levels are accurate.

---

