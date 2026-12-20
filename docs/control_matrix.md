### C1 – Duplicate payment prevention
- Risk: The company pays the same invoice twice, losing cash.
- Control description: The AP system blocks payments that match an
  existing vendor, invoice #, and amount. AP reviews near matches
  before release.
- Type: Preventive (system block) + Detective (AP review)
- Frequency: Per transaction
- Control owner: Accounts Payable Manager
- Key control: Yes
- Framework: COSO Principle 10 (Control Activities)
- Inherent risk: High (likelihood: high, high volume means duplicates would happen often without a check) (impact: high, the company could lose the full invoice amount each time)
- Control effectiveness: (fill in after testing)
- Residual risk: (fill in after testing)
- Test approach: Query all payments for exact and near-match duplicates on vendor, invoice number, amount, and date.
- Data needed: payments, vendor_master

### C2 - Split-transaction monitoring
- Risk: Purchases over the approval limit get paid without manager approval, which could allow unauthorized spending.
- Control description: AP reviews payments to the same vendor within seven days and flags any group whose combined total is above the approval limit.
- Type: Detective (AP review)
- Frequency: Weekly (seven days)
- Control owner: Accounts Payable Manager
- Key control: Yes
- Framework: COSO Principle 10 (Control Activities)
- Inherent risk: High (likelihood: medium, split payments take deliberate effort) (impact: high, the company could lose money due to fraudulent activities)
- Control effectiveness: (fill in after testing)
- Residual risk: (fill in after testing)
- Test approach: Query all payments to the same vendor, within 7 days of each other, with each amount under the limit but over the approval limit when summed together
- Data needed: payments, approval limits

### C3 - Approval authority limits
- Risk: Payments get approved by someone without the authority for that amount, which could allow fraudulent or excessive payments and financial loss
- Control description: The AP system compares the approver's role limit to the payment amount and blocks payment if it's over the limit or has no approver.
- Type: Preventive
- Frequency: Per transaction
- Control owner: Accounts Payable Manager
- Key control: Yes
- Framework: COSO Principle 10 (Control Activities)
- Inherent risk: High (likelihood: medium, approval of the wrong amount could happen by accident) (impact: high, the company could make excessive payments and suffer financial loss).
- Control effectiveness: (fill in after testing)
- Residual risk: (fill in after testing)
- Test approach: Query all payments, look up each approver's role and that role's payment limit, and flag any payment where the amount is over the limit or the approver is missing.
- Data needed: payments, approval limits, user access list

