---
title: "Send Funds via Local Funds Transfer"
pageId: "69b3e869ea357772de95c3a8"
---

## Overview

Local Funds Transfer enables businesses and financial institutions to move money between domestic bank accounts within the same country's banking network. This is one of the most fundamental disbursement capabilities in enterprise banking, supporting payroll runs, supplier payments, refunds, and operational fund movements.

## How It Works

A local funds transfer is initiated by submitting a structured API request containing sender account details, beneficiary account information, the transfer amount, and a transaction reference. The banking platform validates the request, checks available balance, applies compliance screening, and routes the transaction through the appropriate domestic payment rail \(e.g., INSTAPAY, PESONET, ACH, RTGS\).

```text
Client → API Request → Validation → Balance Check → Compliance Screen → Payment Rail → Beneficiary Bank → Confirmation
```

## Key Features

- **Real\-time or batch processing** — supports both immediate single transfers and bulk payroll\-style disbursements
- **Multiple domestic rails** — automatically routes via INSTAPAY \(real\-time\) or PESONET \(batch\) based on amount and urgency
- **Transaction reference tracking** — every transfer carries a unique reference ID for end\-to\-end reconciliation
- **Idempotency support** — duplicate request detection prevents double\-payments
- **Webhook notifications** — real\-time status updates on transfer completion or failure

## API Endpoint

```text
POST /disbursements/local-transfer
```

### Authentication

All requests require an OAuth2 Bearer token with the `sendfunds` scope.

```text
Authorization: Bearer <access_token>
```

### Request Headers

### Request Body

```json
{
  "senderAccountNumber": "1234567890",
  "beneficiaryAccountNumber": "0987654321",
  "beneficiaryBankCode": "RCBC",
  "beneficiaryName": "Juan Dela Cruz",
  "amount": 50000.00,
  "currency": "PHP",
  "remarks": "Supplier Payment - Invoice #INV-2024-001",
  "referenceNumber": "TXN-20240101-0001",
  "transferType": "INSTAPAY"
}
```

### Response

```json
{
  "transactionId": "TXN-20240101-0001",
  "status": "SUCCESS",
  "referenceNumber": "REF-20240101-XYZ",
  "timestamp": "2024-01-01T10:00:00Z",
  "amount": 50000.00,
  "currency": "PHP",
  "message": "Funds transferred successfully"
}
```

## Payment Rails

## Error Codes

## Use Cases

1. **Payroll disbursement** — bulk salary credits to employee accounts
1. **Supplier/vendor payments** — settle invoices to business partners
1. **Customer refunds** — return funds for cancelled transactions
1. **Inter\-company transfers** — move funds between related entities
1. **Insurance claims payout** — disburse approved claim settlements

## Best Practices

- Always include a meaningful `remarks` field for audit trail purposes
- Use `X-Correlation-ID` headers to trace requests across systems
- Implement idempotency keys to handle network retries safely
- Validate beneficiary account before initiating large transfers
- Monitor webhook callbacks to detect and handle failed transfers promptly

## Security Considerations

- Enforce IP whitelisting for API access
- Apply transaction limits per account and per session
- Require multi\-factor authorization for high\-value transfers
- Log all transfer requests for regulatory audit compliance
- Encrypt sensitive fields \(account numbers\) in transit and at rest