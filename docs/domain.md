# Domain (MVP: 交通費)

## Aggregate

- TransportationExpense (Aggregate Root)
  - Id
  - ApplicantId
  - Status (Draft/Submitted/Approved/Rejected)
  - Lines: List<TransportationExpenseLine>
  - TotalAmount (derived)

## Entity

- TransportationExpenseLine
  - Date
  - From
  - To
  - Amount (Money)

## ValueObjects

- Money (amount, currency=JPY)
- ExpenseId
- ApplicantId
