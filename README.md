# ERPNext Ghana Payroll

## Key Finding

For Ghana PAYE calculations where SSNIT Employee contributions must reduce taxable income:

### Salary Component

SSNIT Employee

- Type: Deduction
- Exempted From Income Tax: Enabled

### Income Tax Slab

- Allow Tax Exemption: Enabled

Without enabling "Allow Tax Exemption", ERPNext ignores deductions marked as exempted from income tax during PAYE calculations.

### Verified Result

Gross Pay: 36,458.10

SSNIT Employee: 1,975.50

Taxable Income:

36,458.10 - 1,975.50 = 34,482.60
