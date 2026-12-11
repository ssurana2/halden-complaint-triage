# LLM Task Gate Evidence (C5)

**Selected Complaint:** `complaint_id = 7667381` (from `eval_40.csv`, Learner ID `4032`)  
**True Desk:** `Vehicle loan`  
**Original Predicted Desk:** `Credit reporting`

---

## 1. Exact Original Prompt and Response

### System Prompt
```text
You are a complaint triage router for Halden Credit, a consumer lender. Your job is to assign each customer complaint to exactly one of eight desks.
```

### User Prompt
```text
Read the customer complaint below and route it to the single best desk from this exact list:
- Credit reporting
- Debt collection
- Cards
- Bank and transfers
- Mortgage
- Student loan
- Vehicle loan
- Other lending

Rules:
- Reply with ONLY the exact desk name from the list above.
- Do not include explanations, punctuation, or extra text.

Complaint:
Final vehicle payment on account XXXX ( the only account I had ) was made for {$370.00} on XX/XX/23. VCFS reported a new account, XXXX, on my credit report, showing the same amount due. At no time did I authorize VCFS to open a new account. 

This has been reported to XXXX XXXX ( XXXX ) times in an attempt have the fraudulent account removed. 

I called VCFS and they could not substantiate the actions taken nor the amount " due ''. 

I received another statement for account XXXX dated XX/XX/23 and VCFS still can not provide substantiation.
```

### Exact Original Response
```text
Credit reporting
```

---

## 2. Critique (Specific Weaknesses)

1. **Missing operational definitions for the eight desks:** The original prompt only lists bare category names without defining the boundary between `Credit reporting` (disputes directed at credit bureaus such as Equifax, Experian, or TransUnion) and lender-product desks (`Vehicle loan`, `Cards`, `Mortgage`, etc.). Because the narrative mentions "on my credit report" and "fraudulent account removed," the model defaults to `Credit reporting`.
2. **No tie-breaking rule for multi-topic complaints:** The complaint involves both an underlying auto finance product ("Final vehicle payment on account XXXX", VCFS billing statements) and a secondary credit-reporting symptom. Without an explicit precedence rule instructing the router to classify by the **primary financial product or lender type** rather than downstream reporting effects, the model latches onto the surface phrase "credit report" and misroutes the ticket.

---

## 3. Corrected Prompt and Response

### Corrected System Prompt
```text
You are a complaint triage router for Halden Credit, a consumer lender. Assign each customer complaint to exactly one of eight desks based on the primary financial product or service.
```

### Corrected User Prompt
```text
Read the customer complaint below and route it to the single best desk using these definitions:
- Credit reporting: Complaints directed at credit bureaus / consumer reporting agencies (e.g., Equifax, Experian, TransUnion) or general credit report errors where no specific lender product is the primary issue.
- Debt collection: Complaints about third-party debt collectors or debt collection practices.
- Cards: Credit cards and prepaid cards.
- Bank and transfers: Checking or savings accounts, money transfers, virtual currency, or payment apps (e.g., PayPal).
- Mortgage: Home loans and mortgage servicing.
- Student loan: Federal or private student loans.
- Vehicle loan: Auto loans and vehicle leases (including lender billing, payoff, or reporting disputes on a vehicle account).
- Other lending: Payday, title, personal, or advance loans, and debt/credit management.

Tie-breaking rule:
- Always route by the underlying financial product or lender type rather than a secondary symptom (e.g., an auto lender's billing or credit-reporting dispute goes to Vehicle loan, not Credit reporting).
- Reply with ONLY the exact desk name from the list above.

Complaint:
Final vehicle payment on account XXXX ( the only account I had ) was made for {$370.00} on XX/XX/23. VCFS reported a new account, XXXX, on my credit report, showing the same amount due. At no time did I authorize VCFS to open a new account. 

This has been reported to XXXX XXXX ( XXXX ) times in an attempt have the fraudulent account removed. 

I called VCFS and they could not substantiate the actions taken nor the amount " due ''. 

I received another statement for account XXXX dated XX/XX/23 and VCFS still can not provide substantiation.
```

### Exact Corrected Response
```text
Vehicle loan
```
