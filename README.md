# 💳 Expense Approval Flow

A Power Automate flow for staff expense claims. An employee enters their claim details, and the flow checks the amount. Small claims are recorded in Excel straight away, and larger claims wait for an approver's decision before being recorded as Approved or Rejected.

## 🔄 How It Works

Manual trigger → Condition on amount → Auto record, or Approval then record

1. **Manually trigger a flow**: The employee enters the claim details.
2. **Condition**: The flow checks whether the amount is under the approval limit.
3. **Under the limit (True)**: The claim is added to Excel with the status `Auto Approved`.
4. **At or above the limit (False)**: The flow sends an approval request and waits for the decision. The claim is then added to Excel as `Approved` or `Rejected`.

![Expense Approval flow](img/ExpenseApprovalFlow.png)

## 📝 Flow Inputs

| Input | Type | Description |
|-------|------|-------------|
| EmployeeID | Number | Employee ID of the claimant |
| EmployeeName | Text | Name of the claimant |
| ExpenseDate | Date | Date of the expense |
| Category | Text | Meals, Transport, Office Supplies or Other |
| Amount | Number | Amount being claimed |

## 🗂️ Excel Tracker Columns

| Column | Description |
|--------|-------------|
| Employee ID | From the flow input |
| Employee Name | From the flow input |
| Expense Date | Date of the expense |
| Category | Expense category |
| Amount | Claimed amount |
| Status | Auto Approved, Approved or Rejected |

## ✅ Requirements

- Microsoft 365 account with Power Automate
- Approvals connector
- Excel workbook in OneDrive with a table for the claims

## 🛠️ Setup

1. Create the Excel workbook and format the column headers as a table.
2. In Power Automate, create an instant cloud flow with **Manually trigger a flow**.
3. Add the five inputs listed above.
4. Add a **Condition** that checks whether Amount is less than your limit, for example 500.
5. In the **True** branch, add **Add a row into a table** (Excel) and set Status to `Auto Approved`.
6. In the **False** branch, add **Start and wait for an approval** (Approve/Reject, First to respond) and assign it to the approver's email.
7. After the approval, add a second **Condition** that checks whether Outcome equals `Approve`.
8. In the **Yes** branch, add **Add a row into a table** with Status `Approved`.
9. In the **No** branch, add **Add a row into a table** with Status `Rejected`.
10. Save and test with one small and one large claim.

## ▶️ Usage

1. Open the flow in Power Automate and select **Run**.
2. Enter the employee and expense details.
3. For large claims, the approver receives an approval request by email and in the Approvals app.
4. Open the Excel workbook to see the recorded claim and its status.

## 🩺 Troubleshooting

- **Row added before the approval:** Use **Start and wait for an approval**, not **Create an approval**, which does not wait for a response.
- **Rejected claims shown as approved:** Check that the Outcome condition and the Status values are set in both branches.
- **Table not found:** Make sure the range is formatted as a table.
- **Date format error:** Enter dates as YYYY-MM-DD.
- **Approval not received:** Check the approver email address and the junk folder.

## 🚀 Future Improvements

- Add a second approval level for very large claims
- Email the employee with the final decision
- Add a receipt upload
- Replace the manual trigger with a Microsoft Form
- Build a Power BI dashboard for spend by category

## 🧰 Tech Stack

Power Automate, Approvals, Excel Online (Business), OneDrive
